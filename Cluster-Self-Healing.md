# Cluster Self-Healing

> **Available on `main` after 1.11.0.** Requires a `SnapshotStore` and a
> `SnapshotSerializer` on each catalog you want reconciled.

Sync strategies broadcast *events*: "catalog X was refreshed to hash H, reload".
An event is fire-and-forget. If a follower is restarting, rebalancing its Kafka
consumer, or unreachable when the leader publishes, the event is gone; if the
reload it triggers fails, nobody retries; if the leader's snapshot upload
fails, the event is never sent. Before self-healing, every one of those left a
node serving a different snapshot than the rest of the cluster until an
operator forced a refresh.

Self-healing adds an **anti-entropy loop**: the snapshot store is the
cluster's authoritative state, every node periodically compares itself against
it and repairs any drift on its own, and a newly promoted leader re-establishes
the truth from the data source.

## How It Works

Every node runs a reconciliation pass on an interval (default 30 seconds, plus
up to 20 % random jitter so nodes do not hit the store in lockstep). For each
catalog with a serializer the pass calls `SnapshotStore.describe`, which
returns the store's metadata (hash, version, timestamp) without downloading
the snapshot, and compares that hash with the **applied store hash**: the hash
of the store object this node last loaded or wrote.

| Role     | Store state   | Condition                                | Outcome                                     |
|----------|---------------|------------------------------------------|---------------------------------------------|
| Follower | empty         | —                                        | in sync (the leader has not uploaded yet)   |
| Follower | hash `H`      | `H` equals the applied hash              | in sync                                     |
| Follower | hash `H`      | otherwise                                | **drift** → reload from the store           |
| Leader   | empty or `H`  | applied hash present and equal to `H`    | in sync                                     |
| Leader   | empty or `H`  | otherwise                                | **drift** → re-save and re-publish an event |

- A **follower repair** reloads from the store and never falls back to the
  `DataLoader`: the goal is convergence to the authoritative state, not a fresh
  query. A follower whose bootstrap failed (no snapshot in the store, data
  source down) recovers automatically once the store has a snapshot.
- A **leader repair** covers a save that failed during `refreshAndSync`: the
  leader's applied hash is cleared before every save attempt, so the next pass
  re-uploads and re-broadcasts.
- Repairs run through the same per-catalog dispatcher as sync events, so a
  repair and an event reload never race on the same catalog, and the loop is
  the retry mechanism: a failed `describe`, load or save is reported and simply
  retried next pass.

The comparison deliberately uses the *applied* hash and not the in-memory
snapshot hash. The in-memory hash is recomputed after deserializing; with a
serializer whose round trip is not byte-stable it would differ from the stored
hash forever and trigger a reload on every pass.

### Sync stays the fast path

Nothing changes for the happy path: the leader still broadcasts an event and
followers reload within milliseconds. Reconciliation is the safety net that
closes the window when the event is lost, and it does not depend on the sync
channel being healthy — the cluster converges through the store even with
Kafka down.

## Leader Promotion

When a node is promoted to leader it runs an **authoritative refresh** of every
catalog: re-query the `DataLoader`, save to the store, publish an event. This
runs whether or not a snapshot store is configured.

The reason is subtle. A promoted follower may hold a snapshot older than the
one the previous leader uploaded just before dying. Applying the leader rule
above at that moment would push the stale snapshot over the store and make the
whole cluster converge on old data. Re-querying the source is the only way to
avoid that, and it costs one `DataLoader` call per catalog per leadership
change. If that refresh fails (source down) the reconciliation loop remains
the fallback.

## Configuration

```java
Andersoni andersoni = Andersoni.builder()
    .snapshotStore(s3Store)
    .reconciliation(ReconciliationPolicy.of(Duration.ofSeconds(15)))
    .build();
```

| Policy | Behavior |
|---|---|
| not set | `ReconciliationPolicy.defaultPolicy()`: enabled, every 30 s |
| `ReconciliationPolicy.of(interval)` | enabled, `interval` must be positive |
| `ReconciliationPolicy.disabled()` | off |

Reconciliation only runs when a `SnapshotStore` is configured; without one the
policy is ignored and `status()` reports `UNKNOWN`. Catalogs without a
`SnapshotSerializer` are skipped and report `UNKNOWN` too.

> **Upgrade note:** deployments that already have a snapshot store start
> reconciling every 30 seconds as soon as they upgrade. Opt out with
> `ReconciliationPolicy.disabled()` or the Spring property below.

Spring Boot:

```yaml
andersoni:
  reconciliation:
    enabled: true      # default
    interval: 30s      # default
```

## Operations

### Forcing a pass

```java
andersoni.reconcile();
```

Runs a pass as soon as possible on the reconciler thread and returns. It never
queries the `DataLoader`: followers reload from the store if it moved, the
leader re-uploads if the store is behind. This is the operational replacement
for "restart the pod" or "hit the refresh endpoint" when a node looks stale.
It is a no-op when reconciliation is inactive and throws
`IllegalStateException` after `stop()`.

### Watching convergence

```java
AndersoniStatus status = andersoni.status();
status.inSync();                          // false if any catalog is DRIFTED
for (AndersoniStatus.CatalogStatus c : status.catalogs()) {
    c.syncState();                        // IN_SYNC, DRIFTED or UNKNOWN
    c.lastReconciledAt();                 // Optional<Instant> of the last pass
    c.available();                        // false while a failed bootstrap is unrepaired
}
```

Metrics (see [[Observability]]): `driftDetected` once per drifted catalog per
pass, `driftRepaired` once per successful repair, `reconcileFailed` when a
step throws. The Datadog module emits them as counters
`andersoni.reconcile.drift_detected`, `andersoni.reconcile.drift_repaired`,
`andersoni.reconcile.failed`, plus the gauge `andersoni.catalog.in_sync`
(1 or 0 per catalog), which is the signal to alert on.

### Cost

One `describe` per catalog per node per interval. With S3 that is a
`HeadObject` request (10 nodes × 5 catalogs at 30 s ≈ 144k requests a day,
cents). The filesystem store reads only the file header.

A custom `SnapshotStore` that does not override `describe` inherits a default
that calls `load` and discards the bytes — correct, but a full download per
catalog per node per interval. Override it; the store class in use is logged
at INFO when reconciliation starts so the omission is easy to spot.

### Local `refresh(name)`

`Andersoni.refresh(name)` refreshes a catalog locally without publishing.
With reconciliation active, on the leader the next pass picks it up, re-uploads
and re-broadcasts it, so it becomes cluster-visible within one interval; on a
follower it is overwritten by the store on the next pass. The store is the
authority.

## Guarantees and Limits

- A drifted node repairs itself within one interval (plus jitter) as long as
  the store is reachable and the catalog has a serializer.
- A leader repair publishes at most one event and never a request, so the
  refresh-request propagation graph stays acyclic
  (see [[Correctness & Guarantees]]).
- Two leaders overlapping during a lease handover may each re-save once per
  interval until the lease settles; followers converge to whichever wrote last.
- `syncState` is the state recorded by the *last* pass. After a repair it reads
  `IN_SYNC` optimistically until the next pass confirms it.
- Catalogs without a serializer keep the previous, event-only behavior.

## Verified Scenarios

The Docker-based integration tests in `andersoni-cluster-it` prove convergence
end to end on a three-node cluster sharing a snapshot store:

| Scenario | What is broken | What must happen |
|---|---|---|
| Kafka outage | Kafka stopped before a leader refresh | all nodes converge through the store and report `IN_SYNC` |
| Leader dies | the leader refreshes, followers miss the event, the leader is killed | a promoted follower re-queries the source and the survivors converge on fresh data |
| Failed save | the store rejects the leader's upload | followers stay put; once the store recovers the leader re-uploads and re-publishes |
| Isolated follower | one follower drops every Kafka event | it converges through the store while the others converge through Kafka |
| Failed bootstrap | a follower starts with the source down and an empty store | it stays unavailable until the leader uploads, then recovers on its own |
