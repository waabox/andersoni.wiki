# Observability

## AndersoniMetrics

Andersoni provides an `AndersoniMetrics` interface for integrating with your monitoring system (Micrometer, Prometheus, Datadog, etc.).

```java
public interface AndersoniMetrics {

    /** Called when a snapshot is loaded (bootstrap, refresh, or restore). */
    void snapshotLoaded(String catalogName, String source);

    /** Called when a catalog refresh fails. */
    void refreshFailed(String catalogName, Throwable cause);

    /** Called when index size is computed after a refresh. */
    void indexSizeReported(String catalogName, String indexName, long estimatedSizeBytes);

    /** Called when the Andersoni engine has fully started. Since 1.6.0. */
    default void start(Collection<Catalog<?>> catalogs, String nodeId) {}

    /** Called when the Andersoni engine is stopping. Since 1.6.0. */
    default void stop() {}
}
```

### Lifecycle Methods (since 1.6.0)

The `start()` and `stop()` methods enable metrics implementations to run their own periodic reporting. Andersoni calls `start()` after all catalogs are bootstrapped and sync is wired, passing the registered catalogs and the node identifier. It calls `stop()` before shutting down the engine. Both methods have empty default implementations, so existing code is unaffected.

### Default: NoopAndersoniMetrics

If no `AndersoniMetrics` bean is provided, Andersoni uses a no-op implementation that does nothing. No metrics overhead unless you opt in.

---

## Datadog Integration (since 1.6.0)

> Module: `andersoni-metrics-datadog`

The `andersoni-metrics-datadog` module provides a ready-to-use `AndersoniMetrics` implementation that reports metrics to Datadog via the DogStatsD protocol.

### Dependency

```xml
<dependency>
    <groupId>io.github.waabox</groupId>
    <artifactId>andersoni-metrics-datadog</artifactId>
    <version>1.11.0</version>
</dependency>
```

### Configuration

Three ways to create the metrics reporter:

```java
// 1. K8s autodiscovery — zero config
//    Resolves agent from DD_AGENT_HOST / DD_DOGSTATSD_URL env vars
DatadogAndersoniMetrics metrics = DatadogAndersoniMetrics.create();

// 2. Custom configuration
DatadogAndersoniMetrics metrics = DatadogAndersoniMetrics.create(
    DatadogMetricsConfig.builder()
        .host("custom-host")
        .port(9125)
        .prefix("myapp.andersoni")
        .constantTags("service:my-app", "env:production")
        .pollingInterval(Duration.ofSeconds(60))
        .build());

// 3. User-provided StatsDClient (module does NOT close it on stop)
DatadogAndersoniMetrics metrics = DatadogAndersoniMetrics.create(statsDClient);
```

Then wire it into Andersoni:

```java
Andersoni andersoni = Andersoni.builder()
    .nodeId(System.getenv("HOSTNAME"))  // pod name in K8s
    .metrics(DatadogAndersoniMetrics.create())
    .build();
```

### Configuration Options

| Option | Default | Description |
|---|---|---|
| `host` | `null` (autodiscovery via `DD_AGENT_HOST`) | DogStatsD agent host |
| `port` | `8125` | DogStatsD agent port |
| `prefix` | `"andersoni"` | Metric name prefix |
| `constantTags` | `{}` | Tags added to every metric (e.g. `"service:my-app"`) |
| `pollingInterval` | `30s` | Gauge reporting interval |

**K8s autodiscovery:** When `host` is null, the DogStatsD client resolves the agent address from `DD_DOGSTATSD_URL` or `DD_AGENT_HOST` environment variables, falling back to `localhost:8125`. In K8s with the Datadog Agent DaemonSet, this works out of the box with zero configuration.

### Metrics Reference

#### Gauges (reported every polling interval)

| Metric | Tags | Description |
|---|---|---|
| `andersoni.catalog.items` | `catalog`, `node` | Number of items in the current snapshot |
| `andersoni.catalog.memory.bytes` | `catalog`, `node` | Estimated total memory of the catalog |
| `andersoni.catalog.version` | `catalog`, `node` | Current snapshot version number |
| `andersoni.index.memory.bytes` | `catalog`, `index`, `node` | Estimated memory per index |
| `andersoni.index.keys` | `catalog`, `index`, `node` | Number of unique keys per index |
| `andersoni.catalog.in_sync` | `catalog`, `node` | 1 while the catalog matches the snapshot store, 0 from a detected drift until it is repaired |

#### Counters (reported on event)

| Metric | Tags | Description |
|---|---|---|
| `andersoni.catalog.snapshot.loaded` | `catalog`, `node`, `source` | Incremented on each successful snapshot load |
| `andersoni.catalog.refresh.failed` | `catalog`, `node` | Incremented on each refresh failure |
| `andersoni.sync.published` | `catalog`, `node` | Leader broadcast a refresh result to peers |
| `andersoni.sync.requested` | `catalog`, `node` | Follower asked the leader to refresh (since 1.10.2) |
| `andersoni.sync.received` | `catalog`, `node` | A refresh event from another node was accepted |
| `andersoni.sync.publish.failed` | `catalog`, `node` | Publishing a sync message failed |
| `andersoni.sync.receive.failed` | `node` | Handling an inbound sync message failed |
| `andersoni.reconcile.drift_detected` | `catalog`, `node` | A reconciliation pass found the catalog differing from the snapshot store |
| `andersoni.reconcile.drift_repaired` | `catalog`, `node` | A reconciliation repair brought the catalog back in sync |
| `andersoni.reconcile.failed` | `catalog`, `node` | A reconciliation step (describe, load, save) failed; retried next pass |

> **`sync.published` vs `sync.requested` (since 1.10.2):** before 1.10.2 a
> follower's `refreshAndSync` and a leader's broadcast were both counted as
> `sync.published`. They are now distinct: `sync.requested` counts a follower
> asking the leader to refresh, `sync.published` counts the leader broadcasting
> the result. A healthy cluster shows requests on followers and publishes on
> the leader.

The `node` tag is included automatically after the engine starts. During bootstrap (before `start()` is called), counters are emitted without the `node` tag.

### How It Works

- **Counters** are emitted immediately on each event (snapshot load, refresh failure, index size report).
- **Gauges** are reported by an internal scheduler (single daemon thread named `andersoni-metrics-datadog-<nodeId>`) that polls catalog state at the configured interval. All reads are lock-free via immutable snapshots.
- **Ownership:** When using the zero-config or custom config factories, the module creates and owns the `StatsDClient`, closing it on `stop()`. When the user provides their own `StatsDClient`, the module does **not** close it — the caller retains ownership.

### Datadog Dashboard Tips

- **Group by `catalog`** to see per-catalog item counts, memory, and version.
- **Group by `node`** to compare snapshot state across pods — detect nodes stuck on old versions.
- **Alert on `catalog.refresh.failed`** to catch data load issues early.
- **Alert on `catalog.in_sync == 0` for longer than two reconciliation intervals** — a node that keeps drifting cannot reach the snapshot store or its repair keeps failing (see [[Cluster Self-Healing]]).
- **Monitor `catalog.memory.bytes`** over time to track memory growth and plan capacity.

### Multi-Node Behavior

Each node reports its own metrics independently with its own `node` tag. This is correct because each node has its own snapshot in memory (which can be at different versions briefly during a refresh). In Datadog, you can:

- **View per-node:** filter by `node:node-1`
- **View aggregated:** Datadog aggregates automatically (avg, max, sum across nodes)

### Cost

Datadog charges per **unique custom metric** (unique combination of metric name + tags), not per push. The polling interval does not affect cost — only the number of catalogs and indices determines the metric count.

---

## Custom Implementation

You can implement `AndersoniMetrics` directly for any monitoring system:

### Example: Micrometer Implementation

```java
@Component
public class MicrometerAndersoniMetrics implements AndersoniMetrics {

    private final MeterRegistry registry;

    public MicrometerAndersoniMetrics(final MeterRegistry registry) {
        this.registry = Objects.requireNonNull(registry);
    }

    @Override
    public void snapshotLoaded(final String catalogName, final String source) {
        registry.counter("andersoni.snapshot.loaded",
            "catalog", catalogName,
            "source", source
        ).increment();
    }

    @Override
    public void refreshFailed(final String catalogName, final Throwable cause) {
        registry.counter("andersoni.refresh.failed",
            "catalog", catalogName,
            "exception", cause.getClass().getSimpleName()
        ).increment();
    }

    @Override
    public void indexSizeReported(final String catalogName,
            final String indexName, final long estimatedSizeBytes) {
        registry.gauge("andersoni.index.size.bytes",
            Tags.of("catalog", catalogName, "index", indexName),
            estimatedSizeBytes
        );
    }
}
```

### Metric Events

| Event | When | Tags |
|---|---|---|
| `snapshotLoaded` | Bootstrap from snapshot, DataLoader, or restore from sync | `catalogName`, `source` ("snapshot", "dataloader") |
| `refreshFailed` | DataLoader throws during refresh | `catalogName`, `cause` |
| `indexSizeReported` | After every refresh, per index | `catalogName`, `indexName`, `estimatedSizeBytes` |
| `syncPublished` | Leader broadcast a refresh result | `catalogName` |
| `syncRequested` | Follower asked the leader to refresh (since 1.10.2) | `catalogName` |
| `syncReceived` | A refresh event from another node was accepted | `catalogName` |
| `syncPublishFailed` | Publishing a sync message failed | `catalogName`, `cause` |
| `syncReceiveFailed` | Handling an inbound sync message failed | `cause` |
| `driftDetected` | Reconciliation found the catalog off the store | `catalogName` |
| `driftRepaired` | Reconciliation repair succeeded | `catalogName` |
| `reconcileFailed` | Reconciliation step threw; retried next pass | `catalogName`, `cause` |

---

## CatalogInfo & IndexInfo

Use `andersoni.info(catalogName)` to get runtime statistics about a catalog:

```java
CatalogInfo info = andersoni.info("events");

info.catalogName();              // "events"
info.itemCount();                // 50000
info.totalEstimatedSizeBytes();  // 14680064
info.totalEstimatedSizeMB();     // 14.0

for (IndexInfo index : info.indices()) {
    index.name();                // "by-sport"
    index.uniqueKeys();          // 12
    index.totalEntries();        // 50000
    index.estimatedSizeBytes();  // 4893354
    index.estimatedSizeMB();     // 4.67
}
```

### Memory Estimation

The memory estimation accounts for:
- **HashMap overhead**: base size + bucket array + entry nodes
- **ArrayList overhead**: per-list base size + element references
- **String keys**: estimated character count per key

This is a structural estimate — it does not include the actual item object sizes, only the index data structures.

**Note:** `Snapshot.indexInfo()` currently estimates memory for equality-based indices only. Sorted indices and reversed-key indices are not included in the estimation.

### REST Endpoint Example

Expose catalog info as a health/monitoring endpoint:

```java
@GetMapping("/events/info")
public Map<String, Object> info() {
    final CatalogInfo info = andersoni.info("events");
    final Snapshot<?> snapshot = andersoni.catalogs().stream()
        .filter(c -> c.name().equals("events"))
        .findFirst()
        .map(Catalog::currentSnapshot)
        .orElseThrow();

    return Map.of(
        "catalogName", info.catalogName(),
        "version", snapshot.version(),
        "hash", snapshot.hash(),
        "createdAt", snapshot.createdAt(),
        "itemCount", info.itemCount(),
        "indices", info.indices(),
        "totalEstimatedSizeMB", info.totalEstimatedSizeMB()
    );
}
```

---

## AndersoniStatus

> **Since 1.10.2**

`andersoni.status()` returns a read-only snapshot of the whole node's
operational state in one call — node identity, leadership, and per-catalog
version/hash/size — so a health endpoint or a cross-node convergence check does
not have to stitch it together from `info()` and `currentSnapshot()`:

```java
AndersoniStatus status = andersoni.status();

status.nodeId();        // "node-1"
status.leader();        // true if this node currently holds leadership

for (AndersoniStatus.CatalogStatus c : status.catalogs()) {
    c.catalogName();      // "events"
    c.available();        // false if the catalog failed to load / is not ready
    c.version();          // current snapshot version
    c.hash();             // current snapshot content hash
    c.hashComparable();   // see below (since 1.11.0)
    c.itemCount();        // number of items in the snapshot
    c.estimatedSizeMB();  // estimated in-memory size of the indices
    c.syncState();        // IN_SYNC, DRIFTED or UNKNOWN (see below)
    c.lastReconciledAt(); // Optional<Instant> of the last reconciliation pass
}
status.inSync();        // false if any catalog is DRIFTED
```

### syncState

> **Available on `main` after 1.11.0**

`syncState` is what the last reconciliation pass found: `IN_SYNC` when the
catalog matched the snapshot store, `DRIFTED` when it did not and a repair was
dispatched, `UNKNOWN` when reconciliation is inactive for it (no snapshot
store, no serializer, disabled policy, or no pass yet). `inSync()` is `false`
only when some catalog is `DRIFTED`. `available` is `false` for a catalog whose
bootstrap failed and has not been repaired yet. See [[Cluster Self-Healing]].

### hashComparable

> **Since 1.11.0**

`hashComparable` is `true` only when the catalog has a `SnapshotSerializer`. In
that case the hash is computed over stable serialized bytes and can be compared
across nodes to check convergence. Without a serializer the hash falls back to
`toString()` and is node-local, so `hashComparable` is `false` and the `hash`
value must **not** be compared between nodes. See
[[Correctness & Guarantees#hash-computation|Hash Computation]].

### Health endpoint

```java
@GetMapping("/status")
public AndersoniStatus status() {
    return andersoni.status();
}
```

`CatalogStatus` degrades gracefully: a catalog that is not yet bootstrapped
reports `available=false` with zeroed version/size and an empty hash rather
than throwing, so the endpoint stays up during startup.

---

## Logging

Andersoni uses SLF4J for all internal logging. Key log messages:

| Level | Message | When |
|---|---|---|
| INFO | `Catalog '{name}' bootstrapped from snapshot store` | Snapshot restored |
| INFO | `Catalog '{name}' bootstrapped from data loader` | DataLoader loaded |
| INFO | `Catalog '{name}' refreshed, version {n}, {count} items` | Successful refresh |
| INFO | `Datadog metrics started for node '{id}', polling every {ms}ms` | Datadog metrics started |
| INFO | `Datadog metrics stopped` | Datadog metrics stopped |
| WARN | `Catalog '{name}' bootstrap failed, attempt {n}/{max}` | Retry during bootstrap |
| WARN | `Catalog '{name}' marked as FAILED` | All retries exhausted |
| WARN | `Failed to report gauges for catalog '{name}'` | Gauge polling error (per catalog) |
| ERROR | `Catalog '{name}' refresh failed` | DataLoader throws during refresh |
| DEBUG | `Ignoring refresh event for '{name}' (same hash)` | Hash match, skip |
| DEBUG | `Ignoring refresh event for '{name}' (self-originated)` | Self-node event |
