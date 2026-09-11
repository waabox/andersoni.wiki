# Andersoni

<p align="center">
  <img src="https://github.com/waabox/andersoni/blob/main/assets/logo-tr.png" width="300"/>
</p>

**In-memory indexed cache for Java 21 — lock-free reads, multi-index search, graph-based composite indexes, compound queries, pre-computed views, build hooks, pluggable cross-node sync.**

Andersoni holds entire datasets in memory as immutable snapshots. Readers never block. Writes atomically swap the snapshot. Multiple indices let you query the same data by different keys — all at nanosecond latency. Graph indexes navigate entity relationships and pre-compute composite keys via hotpaths. Compound queries intersect results across multiple indices with short-circuit evaluation. Catalog views let you define typed projections that are pre-computed at build time. Build hooks let you execute custom per-item logic (metrics, validation, logging) during snapshot construction. With a snapshot store configured, the cluster heals itself: nodes that miss a sync event, fail a reload or lose their leader converge back to the store's snapshot without operator intervention (see [[Cluster Self-Healing]]).

## Performance

Benchmarked on Apple M-series, JDK 21, 8 threads. Catalog with 3 regular indices + 3 sorted indices (score, category, date):

| Items | Build Time | Avg Search Latency | Concurrent Throughput | Memory |
|---|---|---|---|---|
| 10,000 | 37 ms | ~65 ns | ~16M ops/s | ~13 MB |
| 100,000 | 120 ms | ~34 ns | ~67M ops/s | ~25 MB |
| 500,000 | 492 ms | ~32 ns | ~176M ops/s | ~14 MB |

Search latency is a `HashMap.get()` on an immutable snapshot — no locks, no synchronization, no copying. Throughput scales linearly with cores because readers never contend with each other.

Build time is the cost of a full refresh: iterate all items, extract keys, populate index maps (HashMap + TreeMap for sorted indexes), wrap in unmodifiable collections, and atomic swap. This happens in a background thread; readers are never blocked during a rebuild.

**Index build strategy:** the build makes a single pass over the dataset. For each item Andersoni computes its views, wraps it, populates every index (regular, multi-key, graph, and sorted) from that one item, and runs any build hooks — then finalizes all index maps as unmodifiable once the pass completes. (Before 1.9.0 the data was iterated once per index; the single-loop build was introduced in 1.9.0, primarily so build hooks have a per-item execution point — see [[Build Hooks]].) The dominant build cost is not the iteration but the HashMap/TreeMap insertions — especially the TreeMap at O(log n) per entry for sorted indexes — which are the same regardless of how the loop is structured.

### Query DSL

Sorted indexes (`indexSorted()`) enable range queries and text pattern matching via a fluent [[Query DSL]]. Average latency per query (100K iterations):

| Operation | Structure | 10,000 | 100,000 | 500,000 |
|---|---|---|---|---|
| `equalTo` | HashMap | ~90 ns | ~55 ns | ~28 ns |
| `between` | TreeMap subMap | ~1.4 us | ~3.5 us | ~10.5 us |
| `greaterThan` | TreeMap tailMap | ~0.7 us | ~2.0 us | ~8.4 us |
| `greaterOrEqual` | TreeMap tailMap | ~0.8 us | ~2.2 us | ~9.1 us |
| `lessThan` | TreeMap headMap | ~0.7 us | ~1.7 us | ~9.3 us |
| `lessOrEqual` | TreeMap headMap | ~0.8 us | ~1.9 us | ~9.5 us |
| `startsWith` | TreeMap subMap | ~1.3 us | ~9.6 us | ~43 us |
| `endsWith` | reversed TreeMap | ~0.3 us | ~0.5 us | ~2.2 us |
| `contains` | key scan | ~2.1 us | ~9.9 us | ~44 us |

### Date Queries (ISO String index)

Dates indexed as ISO strings (`"2024-01-15"`) enable date range and pattern queries. Lexicographic ordering matches chronological ordering, so all sorted index operations work naturally:

| Operation | Example | 10,000 | 100,000 | 500,000 |
|---|---|---|---|---|
| `between` | `"2024-01-01"` to `"2024-03-31"` | ~3.5 us | ~7.2 us | ~19 us |
| `startsWith` | `"2024-06"` (all June 2024) | ~1.3 us | ~2.7 us | ~7.2 us |
| `contains` | `"-15"` (all 15th of month) | ~30 us | ~38 us | ~59 us |

Range operations (`between`, `greaterThan`, etc.) are O(log n + k) where k is the number of matching entries. Text operations (`startsWith`, `endsWith`) use TreeMap prefix scans; `contains` performs a full key scan O(keys). Latency scales with result set size — queries returning fewer items are proportionally faster.

### Graph Index

> **Since 1.5.0**

Graph indexes (`indexGraph()`) navigate entity relationships and pre-compute composite keys via hotpaths. All lookups are O(1). See [[Graph Index]] for full documentation.

Benchmarked with 10,000 publications, 10 countries, 5 categories x 10 subcategories, ~2 events per publication:

| Metric | Value |
|---|---|
| Indexation time | ~23 ms |
| Keys generated | 560 unique, ~57K total entries |
| Memory footprint | ~564 KB |

| Query | Graph Index | indexMulti (manual) |
|---|---|---|
| Country only | ~729 ns | ~34 ns |
| Country + top category | ~605 ns | ~146 ns |
| Country + full path | ~303 ns | — |

Graph indexes trade raw query speed for a **clean domain model**: the entity no longer generates index keys manually. All queries remain sub-microsecond. Memory overhead is minimal — 564 KB for 10K items with 560 unique composite keys.

## When to Use Andersoni

- Read-heavy reference data queried by multiple criteria
- Product catalogs, event listings, pricing tables, sports fixtures
- Configuration data that changes infrequently (minutes/hours, not seconds)
- Datasets that fit in memory (thousands to low millions of items)
- Systems where cross-index consistency matters

## When NOT to Use Andersoni

- Need per-entry TTL or size-bounded eviction — use [Caffeine](https://github.com/ben-manes/caffeine)
- Data changes every few seconds — full snapshot rebuilds are wasteful
- Already have Redis/Hazelcast and it works
- Need strong consistency across nodes
- Dataset is very large (tens of millions+)

## Comparison

| Aspect | Caffeine | Redis / Hazelcast | Spring Cache | **Andersoni** |
|---|---|---|---|---|
| Model | key → value | mutable shared state | cache method results | **immutable snapshot** |
| Multi-index | No | No | No | **Yes** |
| Read latency | ~1 μs | ~0.5–1 ms | per backend | **~30 ns** |
| Consistency | manual | strong | per method/key | **snapshot-level** |
| Cross-node sync | No | built-in | No | **pluggable** |

## Modules

| Module | Purpose |
|---|---|
| `andersoni-core` | Engine, DSL, Snapshot, Graph Index, Query Planner (depends only on slf4j-api + org.json) |
| `andersoni-json-serializer` | Jackson-based snapshot serializer |
| `andersoni-sync-kafka` | Kafka broadcast sync |
| `andersoni-spring-sync-kafka` | Spring Kafka sync with auto-configuration |
| `andersoni-sync-http` | HTTP peer-to-peer sync |
| `andersoni-sync-db` | JDBC polling sync |
| `andersoni-leader-k8s` | Kubernetes Lease leader election |
| `andersoni-snapshot-s3` | S3 snapshot persistence |
| `andersoni-snapshot-fs` | Filesystem snapshot (dev/test) |
| `andersoni-spring-boot-starter` | Spring Boot auto-configuration |
| `andersoni-metrics-datadog` | Datadog DogStatsD metrics |
| `andersoni-admin` | Kubernetes admin console |

## Maven Central

All modules are published under `io.github.waabox`:

```xml
<!-- Core (jackson-databind & slf4j-api dependencies) -->
<dependency>
  <groupId>io.github.waabox</groupId>
  <artifactId>andersoni-core</artifactId>
  <version>1.11.0</version>
</dependency>

<!-- Spring Boot starter -->
<dependency>
  <groupId>io.github.waabox</groupId>
  <artifactId>andersoni-spring-boot-starter</artifactId>
  <version>1.11.0</version>
</dependency>

<!-- Sync strategies -->
<dependency>
  <groupId>io.github.waabox</groupId>
  <artifactId>andersoni-sync-kafka</artifactId>
  <version>1.11.0</version>
</dependency>

<dependency>
  <groupId>io.github.waabox</groupId>
  <artifactId>andersoni-spring-sync-kafka</artifactId>
  <version>1.11.0</version>
</dependency>

<dependency>
  <groupId>io.github.waabox</groupId>
  <artifactId>andersoni-sync-http</artifactId>
  <version>1.11.0</version>
</dependency>

<dependency>
  <groupId>io.github.waabox</groupId>
  <artifactId>andersoni-sync-db</artifactId>
  <version>1.11.0</version>
</dependency>

<!-- Leader election -->
<dependency>
  <groupId>io.github.waabox</groupId>
  <artifactId>andersoni-leader-k8s</artifactId>
  <version>1.11.0</version>
</dependency>

<!-- Snapshot persistence -->
<dependency>
  <groupId>io.github.waabox</groupId>
  <artifactId>andersoni-snapshot-s3</artifactId>
  <version>1.11.0</version>
</dependency>

<dependency>
  <groupId>io.github.waabox</groupId>
  <artifactId>andersoni-snapshot-fs</artifactId>
  <version>1.11.0</version>
</dependency>

<!-- Datadog metrics (since 1.6.0) -->
<dependency>
  <groupId>io.github.waabox</groupId>
  <artifactId>andersoni-metrics-datadog</artifactId>
  <version>1.11.0</version>
</dependency>

<!-- Admin console -->
<dependency>
  <groupId>io.github.waabox</groupId>
  <artifactId>andersoni-admin</artifactId>
  <version>1.11.0</version>
</dependency>
```

Browse all artifacts on [Maven Central](https://central.sonatype.com/search?q=io.github.waabox.andersoni).

## Wiki Contents

1. [[Getting Started]]
2. [[Core Concepts]]
3. [[Correctness & Guarantees]]
4. [[The Catalog DSL]]
5. [[Catalog Views]]
6. [[Build Hooks]]
7. [[Query DSL]]
8. [[Graph Index]]
9. [[Spring Boot Integration]]
10. [[Sync Strategies]]
11. [[Snapshot Persistence]]
12. [[Leader Election]]
13. [[Cluster Self-Healing]]
14. [[Observability]]
15. [[DevOps & Kubernetes]]
16. [[Deployment Guide]]
17. [[FAQ & Troubleshooting]]
