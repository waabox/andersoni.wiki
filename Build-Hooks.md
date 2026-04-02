# Build Hooks

> **Since 1.9.0**

Build hooks let you execute custom logic per item during snapshot build. Use them for metrics, validation, logging, enrichment of external state, or any side-effect that should happen when data is indexed.

## SnapshotBuildHook Interface

```java
@FunctionalInterface
public interface SnapshotBuildHook<T> {
    T process(T item);
}
```

- Receives the original domain object `T`.
- Returns `T` (same or transformed). The return value is passed to the next hook in the chain.
- Hooks execute **after** view computation and **after** indexation for each item.

## Registering Hooks

Register hooks in the catalog DSL with `.hook()`:

```java
Catalog<Event> catalog = Catalog.of(Event.class)
    .named("events")
    .loadWith(() -> repository.findAll())
    .index("by-venue").by(Event::venue, Venue::name)
    .hook(metricsHook, 10)          // priority 10 (executes first)
    .hook(validationHook, 20)       // priority 20
    .hook(loggingHook)              // default priority 100
    .build();
```

### Priority

Hooks are ordered by an `int` priority. **Lower number executes first.** Default priority is `100` when not specified.

```java
// These two are equivalent
.hook(myHook)
.hook(myHook, 100)
```

## Execution Order

During snapshot build, each item goes through this pipeline:

```
for each item in data:
  1. Compute views → create AndersoniCatalogItem (immutable wrapper)
  2. Index the item across all indices (hash, sorted, multi-key, graph)
  3. Execute hooks in priority order (lowest priority number first)
```

Views and indexation operate on the **original item**. Hooks receive the original item too — the return value is chained to the next hook but does not affect indexation or views.

## Use Cases

### Metrics

```java
final AtomicInteger count = new AtomicInteger();

.hook(item -> {
    count.incrementAndGet();
    return item;
}, 10)
```

### Validation

```java
.hook(item -> {
    if (item.name() == null) {
        log.warn("Event {} has null name", item.id());
    }
    return item;
}, 20)
```

### External State Enrichment

```java
final Map<String, Event> latestByVenue = new ConcurrentHashMap<>();

.hook(item -> {
    latestByVenue.merge(item.venue().name(), item,
        (existing, newer) -> newer.date().isAfter(existing.date())
            ? newer : existing);
    return item;
}, 50)
```

### Logging

```java
.hook(item -> {
    log.debug("Indexed: {}", item.id());
    return item;
})  // default priority 100
```

## Error Handling

- Hooks must not throw checked exceptions.
- Runtime exceptions thrown by a hook propagate and abort the snapshot build.
- If a hook throws, the snapshot is **not** swapped — the previous snapshot remains active.

## Single-Loop Build

The snapshot build uses a single loop over the data. Before v1.9.0, the build iterated the data multiple times (once for wrapping, once per index). Now everything happens in one pass per item:

1. View computation
2. Indexation across all index types
3. Hook execution

This is an internal optimization — the behavior is identical. Hooks were the motivation for the single-loop refactor, as they need a per-item execution point.

## Backward Compatibility

Fully backward compatible. Without hooks registered, the build loop does views + indexation exactly as before. No API changes to existing features.

## Complete Example

```java
record Event(String id, String name, Sport sport, Venue venue) {}
record EventSummary(String id, String name) {}

// Metrics collector
final AtomicInteger buildCount = new AtomicInteger();
final Set<String> uniqueVenues = ConcurrentHashMap.newKeySet();

Catalog<Event> catalog = Catalog.of(Event.class)
    .named("events")
    .loadWith(() -> eventRepository.findAll())
    .index("by-sport").by(Event::sport, Sport::name)
    .index("by-venue").by(Event::venue, Venue::name)
    .view(EventSummary.class, e -> new EventSummary(e.id(), e.name()))
    .hook(item -> {
        buildCount.incrementAndGet();
        return item;
    }, 10)
    .hook(item -> {
        uniqueVenues.add(item.venue().name());
        return item;
    }, 20)
    .build();

Andersoni andersoni = Andersoni.builder().nodeId("node-1").build();
andersoni.register(catalog);
andersoni.start();

// After bootstrap:
System.out.println("Indexed " + buildCount.get() + " events");
System.out.println("Unique venues: " + uniqueVenues.size());

// Query with views as usual
List<EventSummary> summaries = andersoni.search(
    "events", "by-venue", "Maracana", EventSummary.class);
```
