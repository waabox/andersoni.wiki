# Query DSL

The Query DSL provides a fluent API for range queries and text pattern matching on sorted indices. It is available since version **1.2.0**.

## Overview

Regular hash indices (`index()`) support only equality lookups via `search()`. Sorted indices (`indexSorted()`) additionally support range queries, comparison queries, and text search via the Query DSL.

```java
// Equality search (works on both hash and sorted indices)
List<Event> results = andersoni.search("events", "by-sport", "Soccer", Event.class);

// Query DSL (requires a sorted index)
List<Event> results = andersoni.query("events", "by-start-time", Event.class)
    .between(startDate, endDate);
```

> **Since 1.2.1:** Both `search()` and `query()` accept an optional `Class<T>` parameter that returns typed results (`List<T>` / `QueryStep<T>`) instead of wildcards (`List<?>` / `QueryStep<?>`). The wildcard versions remain available for backward compatibility.

## Creating a QueryStep

A `QueryStep` is the entry point to the Query DSL. You can create one from `Andersoni` or directly from a `Catalog`:

```java
// From Andersoni — typed (since 1.2.1)
QueryStep<Event> query = andersoni.query("events", "by-start-time", Event.class);

// From Andersoni — wildcard
QueryStep<?> query = andersoni.query("events", "by-start-time");

// From Catalog (index name only, always typed)
QueryStep<Event> query = catalog.query("by-start-time");
```

The `QueryStep` is bound to the snapshot at the moment of creation. Subsequent refreshes do not affect an already-returned `QueryStep`.

## Operations

### equalTo

Works on **any index type** (hash or sorted). Returns items whose key exactly matches the given value.

```java
List<Event> results = andersoni.query("events", "by-name", Event.class)
    .equalTo("El Clasico");
```

**Complexity:** O(1) — delegates to HashMap lookup.

### between

Returns items whose key falls within the given range, **inclusive on both ends**.

```java
LocalDateTime from = LocalDateTime.of(2026, 3, 15, 0, 0);
LocalDateTime to = LocalDateTime.of(2026, 3, 20, 23, 59);

List<Event> results = andersoni.query("events", "by-start-time", Event.class)
    .between(from, to);
```

**Complexity:** O(log n + k) where k is the number of matching entries.

**Requires:** sorted index. Throws `UnsupportedIndexOperationException` on hash-only indices.

### greaterThan

Returns items whose key is **strictly greater than** the given value.

```java
List<Event> results = andersoni.query("events", "by-start-time", Event.class)
    .greaterThan(LocalDateTime.now());
```

**Complexity:** O(log n + k).

### greaterOrEqual

Returns items whose key is **greater than or equal to** the given value.

```java
List<Event> results = andersoni.query("events", "by-start-time", Event.class)
    .greaterOrEqual(LocalDateTime.of(2026, 3, 15, 0, 0));
```

**Complexity:** O(log n + k).

### lessThan

Returns items whose key is **strictly less than** the given value.

```java
List<Event> results = andersoni.query("events", "by-start-time", Event.class)
    .lessThan(LocalDateTime.now());
```

**Complexity:** O(log n + k).

### lessOrEqual

Returns items whose key is **less than or equal to** the given value.

```java
List<Event> results = andersoni.query("events", "by-start-time", Event.class)
    .lessOrEqual(LocalDateTime.of(2026, 3, 31, 23, 59));
```

**Complexity:** O(log n + k).

### startsWith

Returns items whose **String key** starts with the given prefix. Uses a TreeMap prefix scan.

```java
List<Event> results = andersoni.query("events", "by-name", Event.class)
    .startsWith("Champions");
```

**Complexity:** O(log n + k).

**Requires:** sorted index with String keys.

### endsWith

Returns items whose **String key** ends with the given suffix. Uses a reversed-key TreeMap for efficient lookup.

```java
List<Event> results = andersoni.query("events", "by-name", Event.class)
    .endsWith("Final");
```

**Complexity:** O(log n + k).

**Requires:** sorted index with String keys. Throws `UnsupportedIndexOperationException` on non-String sorted indices.

### contains

Returns items whose **String key** contains the given substring.

```java
List<Event> results = andersoni.query("events", "by-name", Event.class)
    .contains("League");
```

**Complexity:** O(keys) — performs a full scan over all unique keys in the sorted index.

**Requires:** sorted index.

## Operations by Key Type

Not all operations are available for all key types. String keys support the full set, while non-String Comparable keys (e.g. `LocalDateTime`, `Integer`) only support range operations:

| Operation | String | LocalDateTime | Integer / Long | Hash-only index |
|-----------|--------|---------------|----------------|-----------------|
| `equalTo` | Yes | Yes | Yes | Yes |
| `between` | Yes | Yes | Yes | No |
| `greaterThan` | Yes | Yes | Yes | No |
| `greaterOrEqual` | Yes | Yes | Yes | No |
| `lessThan` | Yes | Yes | Yes | No |
| `lessOrEqual` | Yes | Yes | Yes | No |
| `startsWith` | Yes | No | No | No |
| `endsWith` | Yes | No | No | No |
| `contains` | Yes | No | No | No |

## Error Handling

### IndexNotFoundException

Thrown when querying an index that does not exist in the catalog.

```java
// Throws IndexNotFoundException: "Index 'non-existent' not found in catalog 'events'"
andersoni.query("events", "non-existent").equalTo("value");
```

### UnsupportedIndexOperationException

Thrown when a range or text operation is called on an index that does not support it.

```java
// Hash index does not support range queries
andersoni.query("events", "by-sport").between("A", "Z");
// → UnsupportedIndexOperationException

// Non-String sorted index does not support endsWith
andersoni.query("events", "by-start-time").endsWith("something");
// → UnsupportedIndexOperationException
```

## Date Queries

Dates can be indexed in two ways, each with different trade-offs:

### As LocalDateTime (native Comparable)

```java
.indexSorted("by-start-time").by(Event::getStartTime, Function.identity())
```

Supports `between`, `greaterThan`, `lessThan`, `greaterOrEqual`, `lessOrEqual`, and `equalTo`. Does **not** support text operations (`startsWith`, `endsWith`, `contains`).

```java
// Events in March 2026
andersoni.query("events", "by-start-time", Event.class)
    .between(
        LocalDateTime.of(2026, 3, 1, 0, 0),
        LocalDateTime.of(2026, 3, 31, 23, 59));

// Events after now
andersoni.query("events", "by-start-time", Event.class)
    .greaterThan(LocalDateTime.now());
```

### As ISO String

```java
.indexSorted("by-date-str").by(Event::getStartTime, dt -> dt.toLocalDate().toString())
```

ISO date strings (`"2026-03-15"`) are lexicographically ordered the same as chronologically, so all sorted operations work — **including text operations**:

```java
// All events in June 2026
andersoni.query("events", "by-date-str", Event.class).startsWith("2026-06");

// All events on the 15th of any month
andersoni.query("events", "by-date-str", Event.class).contains("-15");

// Date range
andersoni.query("events", "by-date-str", Event.class).between("2026-01-01", "2026-03-31");
```

## Complete Example

```java
Catalog<Event> catalog = Catalog.of(Event.class)
    .named("events")
    .loadWith(repository::findAll)
    .index("by-sport").by(Event::getSport, Function.identity())
    .index("by-status").by(Event::getStatus, Function.identity())
    .indexSorted("by-start-time").by(Event::getStartTime, Function.identity())
    .indexSorted("by-name").by(Event::getName, Function.identity())
    .serializer(new EventSnapshotSerializer())
    .refreshEvery(Duration.ofMinutes(5))
    .build();

Andersoni andersoni = Andersoni.builder()
    .nodeId("node-1")
    .build();

andersoni.register(catalog);
andersoni.start();

// Equality on hash index
List<Event> football = andersoni.search("events", "by-sport", "FOOTBALL", Event.class);

// Date range query
List<Event> thisWeek = andersoni.query("events", "by-start-time", Event.class)
    .between(LocalDateTime.now(), LocalDateTime.now().plusWeeks(1));

// Upcoming events
List<Event> upcoming = andersoni.query("events", "by-start-time", Event.class)
    .greaterThan(LocalDateTime.now());

// Past events
List<Event> past = andersoni.query("events", "by-start-time", Event.class)
    .lessThan(LocalDateTime.now());

// Text search by name
List<Event> champions = andersoni.query("events", "by-name", Event.class)
    .startsWith("Champions");

List<Event> finals = andersoni.query("events", "by-name", Event.class)
    .endsWith("Final");

List<Event> league = andersoni.query("events", "by-name", Event.class)
    .contains("League");

// Exact match on sorted index (uses HashMap internally)
List<Event> clasico = andersoni.query("events", "by-name", Event.class)
    .equalTo("El Clasico");
```

## Performance

Average latency per query (100K iterations, Apple M-series, JDK 21):

| Operation | Structure | 10,000 items | 100,000 items | 500,000 items |
|-----------|-----------|-------------|--------------|--------------|
| `equalTo` | HashMap | ~90 ns | ~55 ns | ~28 ns |
| `between` | TreeMap subMap | ~1.4 us | ~3.5 us | ~10.5 us |
| `greaterThan` | TreeMap tailMap | ~0.7 us | ~2.0 us | ~8.4 us |
| `greaterOrEqual` | TreeMap tailMap | ~0.8 us | ~2.2 us | ~9.1 us |
| `lessThan` | TreeMap headMap | ~0.7 us | ~1.7 us | ~9.3 us |
| `lessOrEqual` | TreeMap headMap | ~0.8 us | ~1.9 us | ~9.5 us |
| `startsWith` | TreeMap subMap | ~1.3 us | ~9.6 us | ~43 us |
| `endsWith` | reversed TreeMap | ~0.3 us | ~0.5 us | ~2.2 us |
| `contains` | key scan | ~2.1 us | ~9.9 us | ~44 us |

Range operations are O(log n + k) where k is the result set size. `startsWith` and `endsWith` use TreeMap prefix scans. `contains` performs a full key scan O(keys), so it is the slowest operation — still microsecond-level for typical datasets.
