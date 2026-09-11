# Correctness & Guarantees

This page documents the behavioral contracts of Andersoni's refresh mechanism. These are guarantees derived from the implementation, not aspirational goals.

## Snapshot Atomicity

All data and indices live inside an immutable `Snapshot<T>` held by an `AtomicReference`. The swap is a single `AtomicReference.set()` — readers never see partially constructed state.

```
Writer Thread:                        Reader Threads:
  acquire lock
  DataLoader.load()
  build all indices (HashMap)
  increment version
  compute hash (SHA-256)
  create immutable Snapshot
  AtomicReference.set(snapshot)  ───→  visible to all readers
  release lock
```

**Guarantee:** a reader calling `search()` always sees a complete, consistent snapshot — either the old one or the new one, never a mix.

## Lock-Free Reads

`search()` and `currentSnapshot()` never acquire the refresh lock. They perform a volatile read on the `AtomicReference` and operate on the immutable snapshot returned. Readers are never blocked by a concurrent refresh, and there is no contention between readers.

## Write Serialization

All write operations on a single catalog — `bootstrap()`, `refresh()`, `refresh(List<T>)` — are serialized by a `ReentrantLock` inside the `Catalog`. If two threads call `refresh()` on the same catalog simultaneously, the second blocks until the first completes.

This lock is per-catalog. Refreshes on different catalogs are fully independent and can proceed in parallel.

## refreshAndSync() Does NOT Require Leadership

Any node can call `refreshAndSync()` at any time. It is not gated by leader election. This is intentional — it allows API-triggered refreshes from any pod (e.g., a REST endpoint that triggers a data reload after a write).

Scheduled refreshes (via `refreshEvery`) **are** leader-only. The distinction:

| Operation | Leadership Required | Triggered By |
|---|---|---|
| `refreshAndSync(catalogName)` | No | Application code, any node |
| Scheduled refresh | Yes | Internal scheduler, leader only |

**Implication:** if two nodes call `refreshAndSync()` for the same catalog at the same time, both will execute their DataLoaders independently and publish separate `RefreshEvent`s. The cluster converges because each node uses hash comparison to skip redundant updates.

## Concurrent Multi-Node Refresh

When multiple nodes refresh the same catalog simultaneously:

1. Each node acquires its local catalog lock, calls the DataLoader, builds a new snapshot, and swaps it
2. Each node publishes a `RefreshEvent` with its new hash
3. Other nodes receive these events and compare hashes:
   - If the local hash already matches the event's hash → skip (already up-to-date)
   - If the hashes differ → refresh locally

**Convergence:** all nodes eventually hold the same data, assuming the DataLoader returns the same dataset. The hash comparison ensures redundant refreshes are skipped. There is no vector clock, no version ordering, and no conflict resolution — the system relies on the DataLoader being the single source of truth.

**Race condition (benign):** if a node is mid-refresh when an event arrives, the hash check may pass (hashes differ) and trigger a redundant refresh. This is safe — the extra refresh rebuilds the same data and the catalog lock prevents corruption. It is wasted work, not a correctness issue.

## RefreshEvent Contract

```java
public record RefreshEvent(
    String catalogName,
    String sourceNodeId,
    long version,
    String hash,
    Instant timestamp
) {}
```

### No Ordering Guarantee

Events are not ordered. The `version` and `timestamp` fields are informational — they are **not used** for ordering or rejection logic. The only decision mechanism is hash comparison.

This means:
- Out-of-order events are handled correctly. If event B (newer) arrives before event A (older), the node refreshes on B. When A arrives later, its hash may or may not match — if it doesn't, a refresh happens but produces the same (current) data from the DataLoader.
- Duplicate events are harmless. If the same event arrives twice, the second is skipped because the hash already matches.

### Self-Event Filtering

Events where `sourceNodeId` matches the local node ID are always ignored. This prevents a node from reacting to its own refresh broadcast.

### Hash-Based Deduplication

When a `RefreshEvent` arrives, the sync listener:

1. Checks `sourceNodeId == localNodeId` → ignore if self
2. Checks `localSnapshot.hash() == event.hash()` → ignore if already up-to-date
3. Otherwise → trigger refresh (try SnapshotStore first, fall back to DataLoader)

**This is the only deduplication mechanism.** There are no sequence numbers, no idempotency keys, and no delivery receipts.

## Idempotency

| Level | Idempotent? | Details |
|---|---|---|
| **Protocol** | Yes | Hash comparison prevents redundant downstream refreshes |
| **Local execution** | No | Calling `refresh()` twice rebuilds indices twice, even if data hasn't changed |

At the cluster level, hash-based deduplication provides effective idempotency: if the data hasn't changed, other nodes skip the refresh. Locally, each `refresh()` call does real work (DataLoader call, index build, snapshot swap) regardless of whether the data changed.

## Hash Computation

The hash determines whether a refresh is necessary. Its reliability depends on the serializer:

### With SnapshotSerializer (recommended)

```
SHA-256( serializer.serialize(data) )
```

The serializer converts `List<T>` to `byte[]`. The hash is deterministic: same data produces the same hash every time, across all nodes. **This is the only way to get reliable hash-based deduplication.**

> **Determinism is part of the `SnapshotSerializer` contract (since 1.11.0).**
> `serialize()` is what produces the content hash, so identical items must
> always produce identical bytes on any node/JVM: order `Map`/`Set` entries by
> key, fix object property order, and embed no run-varying values. The Jackson
> serializer does this by default. A non-deterministic serializer does not
> corrupt data, but it defeats the hash comparison — nodes with identical data
> compute different hashes and reload on every event.

### Without SnapshotSerializer (unreliable)

```
SHA-256( item1.toString() + 0x00 + item2.toString() + 0x00 + ... )
```

Falls back to `Object.toString()` for each item. For most objects, `toString()` includes the identity hash code (memory address), which is different for every instance — even if the data is identical. **This means every refresh produces a different hash, and deduplication never works.**

**Contract:** always provide a `SnapshotSerializer` in production. Without it, every `RefreshEvent` triggers a refresh on every node, every time.

> **Since 1.11.0:** `AndersoniStatus.CatalogStatus` exposes `hashComparable`,
> which is `false` for a catalog without a serializer. Tooling that compares
> hashes across nodes to check convergence must skip catalogs where
> `hashComparable` is `false` — their hash is node-local and will never match.
> See [[Observability#hashcomparable|AndersoniStatus]].

## Failed Refresh

If the DataLoader throws during a refresh:

- The current snapshot is **unchanged** — the exception occurs before `AtomicReference.set()`
- No `RefreshEvent` is published — sync and snapshot save happen after the refresh succeeds
- `AndersoniMetrics.refreshFailed()` is called
- The error is logged
- Searches continue to work against the previous snapshot

**Guarantee:** a failed refresh never corrupts the current state. The system is always in a valid state.

## Failed Bootstrap

If the DataLoader throws during bootstrap (initial load):

- Retries with exponential backoff per `RetryPolicy` (default: 3 retries, 2 second backoff)
- After all retries exhausted, the catalog is marked as **FAILED**
- Searches on a failed catalog throw `CatalogNotAvailableException`
- Other catalogs are not affected — they bootstrap independently
- With a `SnapshotStore` configured, a follower's failed catalog is repaired automatically once the store holds a snapshot; a promoted leader re-queries the source (see [[Cluster Self-Healing]])

## Cross-Node Convergence

Without a `SnapshotStore`, convergence relies entirely on refresh events: a
node that misses one stays stale until the next refresh. With a store and a
serializer, the reconciliation loop guarantees that a node whose applied
snapshot differs from the store's converges within one interval (default
30 s) as long as the store is reachable — regardless of the sync channel's
health. A leader repair publishes at most one `EVENT` and never a `REQUEST`,
so the propagation graph stays acyclic. Details, decision table and limits in
[[Cluster Self-Healing]].

## Snapshot Visibility Timeline

```
t0: Snapshot S1 is current (version=1, hash="aaa")
t1: refreshAndSync() called
t2: DataLoader.load() returns new data
t3: Indices built, version=2, hash="bbb"
t4: AtomicReference.set(S2) ← readers now see S2
t5: Snapshot saved to SnapshotStore (if configured)
t6: RefreshEvent published via SyncStrategy
t7: Other nodes receive event, compare hash "bbb" vs local hash
```

Between t1 and t4, readers see S1. After t4, readers see S2. There is no window where readers see inconsistent data.

Note that the SnapshotStore save (t5) and event publication (t6) happen **after** the local swap. If save or publish fails, the local node has the new data but other nodes don't know about it yet. They will catch up on the next scheduled refresh, manual trigger, or — with a `SnapshotStore` — the next reconciliation pass, which also re-uploads and re-publishes a snapshot whose save failed.

## Summary

| Aspect | Guarantee |
|---|---|
| **Snapshot swap** | Atomic (`AtomicReference.set`), never partial |
| **Readers during refresh** | Never blocked, always see consistent snapshot |
| **Write concurrency** | Serialized per catalog via `ReentrantLock` |
| **refreshAndSync** | Any node, any time, no leadership required |
| **Concurrent multi-node refresh** | Safe; converges via hash comparison |
| **Event ordering** | Not guaranteed; hash comparison is order-independent |
| **Event deduplication** | Hash-based; effective only with `SnapshotSerializer` |
| **Idempotency** | Protocol-level (hash skip); not at execution level |
| **Failed refresh** | Current snapshot unchanged, no event published |
| **Failed bootstrap** | Catalog marked FAILED after retries; others unaffected; repaired by reconciliation once the store has a snapshot |
| **Cross-node convergence** | With a `SnapshotStore`: drift repaired within one reconciliation interval; leader promotion re-queries the source |
| **Hash reliability** | Deterministic only with `SnapshotSerializer` |
