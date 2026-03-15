# Core Concepts

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                        Andersoni                            │
│                                                             │
│  ┌───────────┐  ┌───────────┐  ┌───────────┐                │
│  │ Catalog A │  │ Catalog B │  │ Catalog C │  ...           │
│  │           │  │           │  │           │                │
│  │ Snapshot ◄┤  │ Snapshot ◄┤  │ Snapshot ◄┤                │
│  │ (atomic)  │  │ (atomic)  │  │ (atomic)  │                │
│  └───────────┘  └───────────┘  └───────────┘                │
│                                                             │
│  ┌────────────────┐  ┌────────────────┐  ┌───────────────┐  │
│  │ SyncStrategy   │  │ LeaderElection │  │ SnapshotStore │  │
│  │ (Kafka/HTTP/DB)│  │ (K8s/Single)   │  │ (S3/FS)       │  │
│  └────────────────┘  └────────────────┘  └───────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

## Andersoni

The main entry point and orchestrator. It manages the lifecycle of all registered catalogs and coordinates sync, leader election, and snapshot persistence.

**Responsibilities:**
- Register and hold catalogs
- Bootstrap all catalogs on `start()`
- Wire sync listeners for cross-node events
- Schedule periodic refreshes (leader-only)
- Provide the `search()` API for equality lookups
- Provide the `query()` API for range and text queries on sorted indices

```java
Andersoni andersoni = Andersoni.builder()
    .nodeId("node-1")
    .syncStrategy(kafkaSync)
    .leaderElection(k8sLease)
    .snapshotStore(s3Store)
    .retryPolicy(RetryPolicy.of(3, Duration.ofSeconds(2)))
    .metrics(customMetrics)
    .build();
```

All builder options are optional with sensible defaults. Without any strategies, Andersoni runs as a single-node in-memory cache.

## Catalog

A Catalog groups a dataset with one or more indices. It holds an `AtomicReference<Snapshot<T>>` that is atomically swapped on every refresh. Readers always see a consistent, immutable view.

```java
Catalog<Event> catalog = Catalog.of(Event.class)
    .named("events")
    .loadWith(() -> repository.findAll())
    .serializer(new EventSnapshotSerializer())
    .refreshEvery(Duration.ofMinutes(5))
    .index("by-sport").by(Event::sport)
    .index("by-venue").by(Event::venue, Venue::name)
    .build();
```

**Key behaviors:**
- `bootstrap()` — loads data for the first time (called by `Andersoni.start()`)
- `refresh()` — reloads from the DataLoader, rebuilds all indices, atomically swaps
- `refresh(List<T>)` — accepts explicit new data (used when restoring from a snapshot)
- `search(indexName, key)` — lock-free equality lookup, returns an unmodifiable list
- `query(indexName)` — returns a `QueryStep` for range and text queries on sorted indices

## Snapshot

An immutable, point-in-time view of a catalog's data and indices. Once created, a Snapshot is never modified.

**Properties:**
- `data()` — the full dataset (unmodifiable list)
- `version()` — monotonically increasing version number
- `hash()` — SHA-256 hash of the serialized data (or `toString()` fallback)
- `createdAt()` — timestamp
- `search(indexName, key)` — index lookup

The immutable snapshot pattern is what makes lock-free reads possible. Multiple threads can read the same snapshot concurrently without any synchronization.

## IndexDefinition

Defines how to extract a search key from each item. Supports composed functions for navigating nested objects.

```java
// Simple key
.index("by-sport").by(Event::sport)

// Composed key (Event → Venue → name)
.index("by-venue").by(Event::venue, Venue::name)
```

At build time, each `IndexDefinition` creates a `HashMap<Object, List<T>>` where keys are the extracted values and values are the matching items. Lookup is O(1).

## SortedIndexDefinition

Extends the index concept with range query and text search support. A sorted index builds three structures simultaneously:

1. **HashMap** — O(1) equality lookups (same as a regular index)
2. **TreeMap** — O(log n + k) range queries (keys must implement `Comparable`)
3. **Reversed-key TreeMap** — efficient `endsWith` for String keys only

```java
// Date-based sorted index
.indexSorted("by-start-time").by(Event::getStartTime, Function.identity())

// String-based sorted index (enables text search)
.indexSorted("by-name").by(Event::getName, Function.identity())
```

The key extraction function must return a `Comparable` type — this is enforced at compile time by generics.

All three maps share the same `List<T>` instances to minimize memory overhead. Empty data produces empty collections. Null intermediate values are stored in the HashMap only (not the TreeMap).

## MultiKeyIndexDefinition

> **Since 1.4.0**

Defines how to extract **multiple** index keys from a single domain object. Unlike `IndexDefinition` which maps each item to a single key, a `MultiKeyIndexDefinition` maps each item to a `List` of keys. The item is indexed under every key in the list.

```java
// Index a publication under all ancestor category IDs
.indexMulti("by-category").by(pub -> pub.category().ancestorIds())
```

This is useful for hierarchical data (category trees, tag lists, permission groups) where an item should be discoverable from any ancestor or group.

The output format is identical to `IndexDefinition.buildIndex()`, so `Snapshot` requires no modifications. Lookups remain O(1).

## GraphIndexDefinition

> **Since 1.5.0**

Defines a graph-based composite index that navigates entity relationships via traversals and pre-computes hotpath keys for O(1) lookups.

```java
// Fan-out: Publication → events[] → country code
// Path: "deportes/futbol" → ["deportes", "deportes/futbol"]
.indexGraph("by-country-category")
    .traverseMany("country", Publication::events, e -> e.country().code())
    .traversePath("category", "/", Publication::categoryPath)
    .hotpath("country", "category")
    .done()
```

**Key behaviors:**
- Three traversal types: `traverse()` (simple), `traverseMany()` (fan-out), `traversePath()` (path splitting)
- Hotpaths declare which combinations to pre-compute as `CompositeKey` entries
- Prefix keys generated automatically at every depth level
- Output is a standard `Map<Object, List<T>>` — no changes to Snapshot
- `maxKeysPerItem` safety limit prevents combinatorial explosion (default: 100)

## QueryPlanner

> **Since 1.5.0**

Selects the best graph index and hotpath for a set of query conditions. Created via `catalog.graphQuery()`.

```java
catalog.graphQuery()
    .where("country").eq("AR")
    .and("category").eq("deportes/futbol")
    .execute();
```

The planner evaluates all hotpaths, picks the one with the longest usable prefix matching the query conditions, builds a `CompositeKey`, and performs a single HashMap lookup. If conditions reference fields not covered by any hotpath, throws `UnsupportedOperationException`.

For the full reference, see [[Graph Index]].

## CompoundQuery

> **Since 1.4.0**

Accumulates multiple conditions across different indices and evaluates them with short-circuit intersection. Created via `andersoni.compound(catalogName)` or `catalog.compound()`.

```java
// Intersect 4 indices in a single query
List<Publication> results = andersoni.compound("publications", Publication.class)
    .where("by-country").equalTo("AR")
    .and("by-category").equalTo("cat-2")
    .and("by-organizer").equalTo("ORG-1")
    .and("by-publish-date").between(startDate, endDate)
    .execute();
```

**Key behaviors:**
- **Short-circuit:** stops immediately when any condition yields an empty result
- **Identity-based intersection:** uses `IdentityHashMap` since items are the same object instances
- **Smallest-set optimization:** places the smaller list in the lookup set for O(min(n, m))
- **Lock-free:** operates on an immutable snapshot captured at query creation time
- Works with all index types: hash, sorted, and multi-key

For a complete reference, see [[Query DSL#compound-queries]].

## QueryStep

A fluent API for querying sorted indices. Created via `andersoni.query(catalogName, indexName)` or `catalog.query(indexName)`.

```java
// Range queries
andersoni.query("events", "by-start-time").between(from, to);
andersoni.query("events", "by-start-time").greaterThan(date);
andersoni.query("events", "by-start-time").lessOrEqual(date);

// Text search
andersoni.query("events", "by-name").startsWith("Champions");
andersoni.query("events", "by-name").endsWith("Final");
andersoni.query("events", "by-name").contains("League");
```

QueryStep is bound to the snapshot at invocation time — subsequent refreshes do not affect an already-returned QueryStep. For a complete reference of all operations, see [[Query DSL]].

## DataLoader

A functional interface that returns the full dataset. It is called during bootstrap and on every refresh.

```java
@FunctionalInterface
public interface DataLoader<T> {
    List<T> load();
}
```

The DataLoader must return a complete, non-null list. Andersoni does not support partial/incremental updates — every refresh is a full snapshot rebuild.

## RefreshEvent

A record that represents a catalog refresh notification. Published via the SyncStrategy and received by other nodes.

```java
public record RefreshEvent(
    String catalogName,
    String sourceNodeId,
    long version,
    String hash,
    Instant timestamp
) {}
```

When a node receives a RefreshEvent:
1. If `sourceNodeId` matches the local node → ignored (self-originated)
2. If `hash` matches the local snapshot → already up-to-date, ignored
3. Otherwise → try loading from SnapshotStore, fall back to DataLoader

## SyncStrategy

Pluggable interface for broadcasting refresh events across nodes.

```java
public interface SyncStrategy {
    void publish(RefreshEvent event);
    void subscribe(RefreshListener listener);
    void start();
    void stop();
}
```

Three implementations: [[Sync Strategies|Kafka, HTTP, DB Polling]].

## LeaderElectionStrategy

Determines which node is the leader. The leader is responsible for:
- Executing DataLoaders during bootstrap
- Running scheduled refreshes
- Uploading snapshots to the SnapshotStore

```java
public interface LeaderElectionStrategy {
    void start();
    boolean isLeader();
    void onLeaderChange(LeaderChangeListener listener);
    void stop();
}
```

Two implementations: [[Leader Election|K8s Lease, Single Node]].

## SnapshotStore

Persists serialized snapshots for fast cold-start recovery. New nodes restore from the snapshot instead of hitting the database.

```java
public interface SnapshotStore {
    void save(String catalogName, SerializedSnapshot snapshot);
    Optional<SerializedSnapshot> load(String catalogName);
}
```

Two implementations: [[Snapshot Persistence|S3, Filesystem]].

## SnapshotSerializer

Converts a list of items to/from bytes. Required for snapshot persistence and deterministic hash computation.

```java
public interface SnapshotSerializer<T> {
    byte[] serialize(List<T> items);
    List<T> deserialize(byte[] data);
}
```

Without a serializer, hash computation falls back to `toString()` which may produce unreliable results. Always provide a serializer in production.

## Bootstrap Flow

```
Andersoni.start()
  │
  ├─ Start leader election
  │
  ├─ For each catalog:
  │   ├─ Try load from SnapshotStore (if configured)
  │   │   ├─ Success → done
  │   │   └─ Fail ↓
  │   ├─ If leader:
  │   │   ├─ Call DataLoader (with retry)
  │   │   └─ Save snapshot to SnapshotStore
  │   └─ If follower:
  │       ├─ Retry SnapshotStore (10x, waiting for leader upload)
  │       ├─ If promoted to leader mid-bootstrap → switch to DataLoader
  │       └─ After all retries exhausted → catalog marked FAILED
  │
  ├─ Wire sync listener (subscribe to RefreshEvents)
  │
  └─ Schedule periodic refreshes (leader-only)
```

## Refresh & Sync Flow

```
Node A calls refreshAndSync("events")
  │
  ├─ catalog.refresh() → DataLoader.load() → build Snapshot → atomic swap
  ├─ Save snapshot to SnapshotStore (if configured)
  └─ Publish RefreshEvent via SyncStrategy

Nodes B, C receive RefreshEvent
  │
  ├─ sourceNodeId == self? → ignore
  ├─ hash == local hash? → ignore (already up-to-date)
  └─ Otherwise:
      ├─ Try load from SnapshotStore
      └─ Fall back to DataLoader
```
