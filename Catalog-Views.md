# Catalog Views (Projections)

> **Since 1.8.0**

Views are pre-computed projections of domain objects. Instead of always getting the full object `T` from a query, you can request a smaller typed view `V` — without any runtime transformation at query time.

Views are materialized at snapshot build time and stored alongside each item. Querying with a view class resolves the pre-computed projection directly — zero overhead beyond the initial build.

## Defining Views

Register views in the catalog builder using `.view(Class<V>, Function<T, V>)`:

```java
record EventSummary(String id, String name) {}
record EventCard(String id, String name, String imageUrl) {}

Catalog<Event> catalog = Catalog.of(Event.class)
    .named("events")
    .loadWith(() -> repository.findAll())
    .index("by-venue").by(Event::venue, Venue::name)
    .indexSorted("by-date").by(Event::eventDate, EventDate::value)
    .view(EventSummary.class, e -> new EventSummary(e.id(), e.name()))
    .view(EventCard.class, e -> new EventCard(e.id(), e.name(), e.imageUrl()))
    .build();
```

Views are defined at the **catalog level** — any view is accessible from any index or query on that catalog.

### Rules

- The mapper is a `Function<T, V>` — stateless, no access to other items or snapshot context.
- View types must be static classes or records with compile-time type safety.
- Duplicate view type registration on the same catalog throws `IllegalArgumentException`.
- Views are **never indexed**. Indexes always operate on `T`. Views are resolved after the index match.

## Querying with Views

Pass the view class as the last parameter to any query operation. Without a view class, all queries return `List<T>` as before — fully backward compatible.

### Direct Search

```java
// Full object (unchanged)
List<Event> events = andersoni.search("events", "by-venue", "Maracana", Event.class);

// View projection
List<EventSummary> summaries = andersoni.search("events", "by-venue", "Maracana", EventSummary.class);
```

### QueryStep (Range & Text Queries)

Every `QueryStep` operation has a view overload:

```java
// Range
List<EventSummary> upcoming = andersoni.query("events", "by-date")
    .between(startDate, endDate, EventSummary.class);

List<EventSummary> recent = andersoni.query("events", "by-date")
    .greaterThan(cutoffDate, EventSummary.class);

// Text
List<EventSummary> matching = andersoni.query("events", "by-name")
    .startsWith("Champions", EventSummary.class);

List<EventSummary> finals = andersoni.query("events", "by-name")
    .endsWith("Final", EventSummary.class);

List<EventSummary> league = andersoni.query("events", "by-name")
    .contains("League", EventSummary.class);
```

All `QueryStep` operations support views: `equalTo`, `between`, `greaterThan`, `greaterOrEqual`, `lessThan`, `lessOrEqual`, `startsWith`, `endsWith`, `contains`.

### Compound Queries

```java
List<EventCard> cards = andersoni.compound("events")
    .where("by-venue").equalTo("Maracana")
    .and("by-sport").equalTo("Football")
    .execute(EventCard.class);
```

The view class is passed to `execute(Class<V>)`.

### Graph Queries

```java
List<EventSummary> results = andersoni.graphQuery("events", Event.class)
    .where("country").eq("AR")
    .and("category").eq("deportes")
    .execute(EventSummary.class);
```

The view class is passed to `execute(Class<V>)`.

## How It Works Internally

1. At snapshot build time, each `T` is wrapped in an internal `AndersoniCatalogItem<T>` that holds the item plus a `Map<Class<?>, Object>` of pre-computed views.
2. Indexes are built over `T` (extracted from the wrapper) but store the wrapper in index entries.
3. When a query resolves a match, the wrapper is right there — extracting `T` or a view `V` is a direct field access.
4. `AndersoniCatalogItem` is fully internal and never exposed in the public API.

## Serialization

Views are **not persisted**. The `SnapshotSerializer<T>` continues to serialize `List<T>` (raw items only). When a snapshot is restored from the store, views are re-computed by applying the view mappers. This keeps the serialization format unchanged and fully backward compatible with snapshots created before views were introduced.

## CatalogInfo

`catalog.info()` includes view metadata:

```java
CatalogInfo info = catalog.info();
info.viewCount();       // number of registered views
info.viewTypeNames();   // e.g. ["EventSummary", "EventCard"]
```

## Error Handling

| Case | Behavior |
|---|---|
| Query with unregistered view class | `IllegalArgumentException` with message naming the view type and catalog |
| Duplicate `.view()` registration | `IllegalArgumentException` at build time |
| Null view type or mapper | `NullPointerException` at build time |

## Complete Example

```java
// Domain
record Sport(String name) {}
record Venue(String name) {}
record Event(String id, Sport sport, Venue venue, LocalDate date) {}

// Views
record EventSummary(String id, String sportName) {}
record EventCard(String id, String venueName) {}

// Catalog with views
Catalog<Event> catalog = Catalog.of(Event.class)
    .named("events")
    .loadWith(() -> eventRepository.findAll())
    .serializer(new EventSnapshotSerializer())
    .refreshEvery(Duration.ofMinutes(5))
    .index("by-sport").by(Event::sport, Sport::name)
    .index("by-venue").by(Event::venue, Venue::name)
    .indexSorted("by-date").by(Event::date, Function.identity())
    .view(EventSummary.class, e -> new EventSummary(e.id(), e.sport().name()))
    .view(EventCard.class, e -> new EventCard(e.id(), e.venue().name()))
    .build();

Andersoni andersoni = Andersoni.builder().nodeId("node-1").build();
andersoni.register(catalog);
andersoni.start();

// Full objects
List<Event> events = andersoni.search("events", "by-sport", "Football", Event.class);

// Summaries
List<EventSummary> summaries = andersoni.search("events", "by-sport", "Football", EventSummary.class);

// Cards with compound query
List<EventCard> cards = andersoni.compound("events")
    .where("by-sport").equalTo("Football")
    .and("by-date").greaterThan(LocalDate.now())
    .execute(EventCard.class);
```
