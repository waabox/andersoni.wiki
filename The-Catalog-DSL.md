# The Catalog DSL

Andersoni uses a fluent, type-safe builder DSL to define catalogs. The builder guides you through each step with compile-time safety.

## Builder Steps

```
Catalog.of(Type.class)             // 1. Type inference
    .named("catalog-name")         // 2. Name
    .loadWith(dataLoader)          // 3. Data source (DataLoader or static)
    .serializer(serializer)        // 4. Optional: serializer
    .refreshEvery(duration)        // 5. Optional: scheduled refresh
    .index("name").by(fn)          // 6. Hash indices (equality lookup)
    .indexMulti("name").by(fn)     // 7. Multi-key indices (one item, many keys)
    .indexSorted("name").by(fn)    // 8. Sorted indices (range & text queries)
    .indexGraph("name")...done()   // 9. Graph indices (composite keys via traversals)
    .view(V.class, mapper)         // 10. Optional: views (pre-computed projections)
    .hook(hook, priority)          // 11. Optional: build hooks (per-item processing)
    .build()                       // 12. Build
```

## Step 1: Type Inference

```java
Catalog.of(Event.class)
```

Sets the generic type `<T>` for the catalog. All subsequent builder methods are type-safe against this type.

## Step 2: Name

```java
.named("events")
```

The catalog name is used as the key for `search()`, `refreshAndSync()`, snapshot storage, and sync events. It must be unique across all registered catalogs.

## Step 3: Data Source

Choose one:

### DataLoader (dynamic data)

```java
.loadWith(() -> repository.findAll())
```

The `DataLoader<T>` is a functional interface called during bootstrap and on every refresh. It must return a complete, non-null list.

### Static Data

```java
.data(List.of(item1, item2, item3))
```

For datasets that never change. You can still call `catalog.refresh(newList)` to replace the data explicitly.

## Step 4: Serializer (Optional)

```java
.serializer(new EventSnapshotSerializer())
```

A `SnapshotSerializer<T>` converts the dataset to/from `byte[]`. It is required for:
- **Snapshot persistence** (S3, filesystem)
- **Deterministic hash computation** (SHA-256 of serialized bytes)

Without a serializer, the hash falls back to `toString()` which may be unreliable.

### Example Serializer (Jackson)

```java
public class EventSnapshotSerializer implements SnapshotSerializer<Event> {

    private final ObjectMapper mapper;

    public EventSnapshotSerializer() {
        this.mapper = new ObjectMapper();
        this.mapper.registerModule(new JavaTimeModule());
    }

    @Override
    public byte[] serialize(final List<Event> items) {
        try {
            return mapper.writeValueAsBytes(items);
        } catch (final JsonProcessingException e) {
            throw new RuntimeException("Failed to serialize events", e);
        }
    }

    @Override
    public List<Event> deserialize(final byte[] data) {
        try {
            return mapper.readValue(data,
                mapper.getTypeFactory()
                    .constructCollectionType(List.class, Event.class));
        } catch (final IOException e) {
            throw new RuntimeException("Failed to deserialize events", e);
        }
    }
}
```

## Step 5: Scheduled Refresh (Optional)

```java
.refreshEvery(Duration.ofMinutes(5))
```

Enables automatic periodic refresh. **Leader-only** — only the leader node executes the DataLoader and broadcasts the change. Non-leader nodes receive updates via sync.

Requires a `DataLoader` (does not work with `.data()`).

## Step 6: Hash Indices (Equality Lookup)

At least one index (hash or sorted) is required. You can define as many as needed.

### Simple Key

```java
.index("by-sport").by(Event::sport)
```

Extracts the key directly from the item.

### Composed Key

```java
.index("by-venue").by(Event::venue, Venue::name)
```

Applies two functions in sequence: `Event → Venue → String`. If the intermediate value is `null`, the key is `null` and the item is not indexed under that key.

### Multiple Indices

```java
.index("by-sport").by(Event::sport)
.index("by-venue").by(Event::venue, Venue::name)
.index("by-status").by(Event::status)
```

Each hash index creates an independent `HashMap<Object, List<T>>`. Searches on different indices are completely independent. Lookup is O(1).

## Step 7: Multi-Key Indices (One Item, Many Keys)

> **Since 1.4.0**

Multi-key indices index a single item under multiple keys. This is useful for hierarchical data where an item should be discoverable from any ancestor in its hierarchy.

```java
.indexMulti("by-category").by(pub -> pub.category().ancestorIds())
```

The key extraction function returns a `List<?>`. The item is indexed under **every key** in the list. Items whose extractor returns `null` or an empty list are skipped.

### Use Case: Category Trees

Consider a category tree: Entertainment > Sports > Football. A publication in "Football" should be findable when searching for "Sports" or "Entertainment" too:

```java
record Category(String id, String name, List<String> ancestorIds) {}
record Publication(String id, String country, Category category) {}

// Football has ancestors: ["cat-1", "cat-2", "cat-3"]
Category football = new Category("cat-3", "Football",
    List.of("cat-1", "cat-2", "cat-3"));

Catalog<Publication> catalog = Catalog.of(Publication.class)
    .named("publications")
    .loadWith(() -> repo.findPublished())
    .indexMulti("by-category").by(pub -> pub.category().ancestorIds())
    .build();

// Search by any ancestor — all return the football publication
andersoni.search("publications", "by-category", "cat-1"); // Entertainment
andersoni.search("publications", "by-category", "cat-2"); // Sports
andersoni.search("publications", "by-category", "cat-3"); // Football
```

### Internal Structure

A multi-key index produces the same `Map<Object, List<T>>` as a regular hash index. The difference is only at build time: each item contributes multiple entries. Lookups remain O(1).

Multi-key indices share the same name namespace with hash and sorted indices — duplicate names throw `IllegalArgumentException`.

## Step 8: Sorted Indices (Range & Text Queries)

Sorted indices enable range queries (`between`, `greaterThan`, `lessThan`, etc.) and text pattern matching (`startsWith`, `endsWith`, `contains`) via the [[Query DSL]].

A sorted index builds **three structures** simultaneously:
1. **HashMap** — for O(1) equality lookups (same as a regular hash index)
2. **TreeMap** — for O(log n + k) range queries (keys must be `Comparable`)
3. **Reversed-key TreeMap** — for efficient `endsWith` on String keys only

### Declaring Sorted Indices

```java
// Date-based sorted index (Comparable key)
.indexSorted("by-start-time").by(Event::getStartTime, Function.identity())

// String-based sorted index (enables text search)
.indexSorted("by-name").by(Event::getName, Function.identity())
```

The key extraction function must return a `Comparable` type. The compiler enforces this constraint — non-Comparable types will fail at compile time.

### Composed Sorted Key

```java
.indexSorted("by-venue-name").by(Event::getVenue, Venue::getName)
```

Same two-step extraction as hash indices. If the intermediate value is `null`, the item is stored in the HashMap only (not in the TreeMap).

### String Keys vs Non-String Keys

When the key type is `String`, the sorted index also builds a reversed-key TreeMap that powers the `endsWith` operation. Non-String keys (e.g. `LocalDateTime`, `Integer`) do not build this structure — calling `endsWith` on a non-String sorted index throws `UnsupportedIndexOperationException`.

| Key Type | `equalTo` | `between` / `greaterThan` / `lessThan` | `startsWith` | `endsWith` | `contains` |
|---|---|---|---|---|---|
| String | Yes | Yes | Yes | Yes | Yes |
| LocalDateTime | Yes | Yes | No | No | No |
| Integer / Long | Yes | Yes | No | No | No |

### Mixing Hash and Sorted Indices

You can freely combine both types on the same catalog:

```java
Catalog<Event> catalog = Catalog.of(Event.class)
    .named("events")
    .loadWith(repository::findAll)
    .index("by-sport").by(Event::getSport, Function.identity())
    .index("by-status").by(Event::getStatus, Function.identity())
    .indexSorted("by-start-time").by(Event::getStartTime, Function.identity())
    .indexSorted("by-name").by(Event::getName, Function.identity())
    .build();
```

For a complete reference on querying sorted indices, see the [[Query DSL]] page.

## Step 9: Graph Indices (Composite Keys via Traversals)

> **Since 1.5.0**

Graph indices navigate entity relationships via traversals and pre-compute composite keys at hotpath-declared combinations. All lookups are O(1) via HashMap.

```java
.indexGraph("by-country-category")
    .traverseMany("country", Publication::events,
        event -> event.country().code())
    .traversePath("category", "/", Publication::categoryPath)
    .hotpath("country", "category")
    .maxKeysPerItem(50)  // optional, default 100
    .done()
```

### Traversal Types

| Type | DSL | Produces |
|---|---|---|
| Simple | `.traverse("name", T::value)` | 1 value per item |
| Fan-out | `.traverseMany("name", T::collection, C::value)` | N distinct values |
| Path | `.traversePath("name", "/", T::path)` | N prefix keys per segment |

### Hotpaths

A hotpath declares which traversals to combine. The engine generates the cartesian product plus prefix keys at every depth level:

```java
.hotpath("country", "category")
// For country=["AR","MX"] and categoryPath="deportes/futbol":
// CompositeKey("AR"), CompositeKey("MX"),
// CompositeKey("AR","deportes"), CompositeKey("AR","deportes/futbol"),
// CompositeKey("MX","deportes"), CompositeKey("MX","deportes/futbol")
```

### Querying

```java
// Country only
catalog.graphQuery().where("country").eq("AR").execute();

// Country + top category (matches all subcategories)
catalog.graphQuery().where("country").eq("AR")
    .and("category").eq("deportes").execute();

// Country + specific subcategory
catalog.graphQuery().where("country").eq("AR")
    .and("category").eq("deportes/futbol").execute();
```

The query planner automatically selects the best hotpath. See [[Graph Index]] for the full reference.

## Step 10: Views (Optional)

> **Since 1.8.0**

Views define pre-computed projections of the domain object into smaller typed objects. They are materialized at snapshot build time and stored alongside each item. See [[Catalog Views]] for the full reference.

```java
record EventSummary(String id, String name) {}
record EventCard(String id, String name, String imageUrl) {}

.view(EventSummary.class, e -> new EventSummary(e.id(), e.name()))
.view(EventCard.class, e -> new EventCard(e.id(), e.name(), e.imageUrl()))
```

Views are catalog-wide — accessible from any index or query. Query with a view class to get `List<V>` instead of `List<T>`:

```java
List<EventSummary> summaries = andersoni.search("events", "by-venue", "Maracana", EventSummary.class);
```

## Step 11: Build Hooks (Optional)

> **Since 1.9.0**

Build hooks execute custom per-item logic during snapshot build. See [[Build Hooks]] for the full reference.

```java
.hook(item -> { metrics.count("indexed"); return item; }, 10)
.hook(item -> { validate(item); return item; }, 20)
.hook(item -> { log.debug("Built: {}", item); return item; })  // default priority 100
```

Hooks execute after view computation and indexation. Priority is an int — lower executes first. Default is 100.

## Step 12: Build

```java
.build()
```

Returns an immutable `Catalog<T>` ready to be registered with `Andersoni`.

## Complete Example

```java
Catalog<Event> events = Catalog.of(Event.class)
    .named("events")
    .loadWith(() -> eventRepository.findAll())
    .serializer(new EventSnapshotSerializer())
    .refreshEvery(Duration.ofMinutes(5))
    .index("by-sport").by(Event::sport)
    .index("by-venue").by(Event::venue, Venue::name)
    .index("by-status").by(Event::status)
    .indexMulti("by-tags").by(Event::tags)
    .indexSorted("by-start-time").by(Event::getStartTime, Function.identity())
    .indexSorted("by-name").by(Event::getName, Function.identity())
    .indexGraph("by-country-category")
        .traverseMany("country", Event::organizers, Organizer::countryCode)
        .traversePath("category", "/", Event::categoryPath)
        .hotpath("country", "category")
        .done()
    .view(EventSummary.class, e -> new EventSummary(e.id(), e.sport()))
    .build();

Andersoni andersoni = Andersoni.builder()
    .nodeId("node-1")
    .build();

andersoni.register(events);
andersoni.start();

// Equality search (hash index)
List<?> soccer = andersoni.search("events", "by-sport", "Soccer");

// Range query (sorted index)
List<?> upcoming = andersoni.query("events", "by-start-time")
    .greaterThan(LocalDateTime.now());

// Text search (sorted index with String keys)
List<?> champions = andersoni.query("events", "by-name")
    .startsWith("Champions");

// Compound query (multi-index intersection)
List<Event> results = andersoni.compound("events", Event.class)
    .where("by-sport").equalTo("Soccer")
    .and("by-tags").equalTo("champions-league")
    .and("by-start-time").greaterThan(LocalDateTime.now())
    .execute();

// Graph query (composite key with query planner)
List<Event> arSports = catalog.graphQuery()
    .where("country").eq("AR")
    .and("category").eq("deportes")
    .execute();
```
