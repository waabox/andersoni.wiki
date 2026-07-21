# Getting Started

## Requirements

- Java 21+
- Maven 3.9+ (or Gradle equivalent)

## Add the Dependency

```xml
<dependency>
  <groupId>io.github.waabox</groupId>
  <artifactId>andersoni-core</artifactId>
  <version>1.11.0</version>
</dependency>
```

## Minimal Example (Standalone)

No Spring Boot required. This example loads a list of events into a catalog with two indices and searches by sport and venue.

```java
import org.waabox.andersoni.Andersoni;
import org.waabox.andersoni.Catalog;

// 1. Define your domain model
record Venue(String name, String city) {}
record Event(String name, String sport, Venue venue) {}

// 2. Build a Catalog with indices
Catalog<Event> catalog = Catalog.of(Event.class)
    .named("events")
    .data(List.of(
        new Event("Final", "Soccer", new Venue("Wembley", "London")),
        new Event("Semifinal", "Soccer", new Venue("Camp Nou", "Barcelona")),
        new Event("Game 7", "Basketball", new Venue("MSG", "New York"))
    ))
    .index("by-sport").by(Event::sport)
    .index("by-venue").by(Event::venue, Venue::name)
    .build();

// 3. Create the engine and start
Andersoni andersoni = Andersoni.builder()
    .nodeId("local-node")
    .build();

andersoni.register(catalog);
andersoni.start();

// 4. Search
List<?> soccer = andersoni.search("events", "by-sport", "Soccer");
// → [Final, Semifinal]

List<?> msg = andersoni.search("events", "by-venue", "MSG");
// → [Game 7]

// 5. Shutdown
andersoni.stop();
```

## With a DataLoader

For dynamic data that comes from a database or external service, use a `DataLoader` instead of `.data()`:

```java
Catalog<Event> catalog = Catalog.of(Event.class)
    .named("events")
    .loadWith(() -> eventRepository.findAll())   // DataLoader
    .index("by-sport").by(Event::sport)
    .index("by-venue").by(Event::venue, Venue::name)
    .build();
```

When `andersoni.start()` is called, the DataLoader is invoked to bootstrap the catalog. Later, you can refresh the data:

```java
// Refresh from the DataLoader and broadcast the change to other nodes
andersoni.refreshAndSync("events");
```

## With Scheduled Refresh

To automatically refresh a catalog on a fixed interval:

```java
Catalog<Event> catalog = Catalog.of(Event.class)
    .named("events")
    .loadWith(() -> eventRepository.findAll())
    .refreshEvery(Duration.ofMinutes(5))          // auto-refresh every 5 min
    .index("by-sport").by(Event::sport)
    .build();
```

Scheduled refreshes are **leader-only** — only the leader node executes the DataLoader and broadcasts the change.

## With Sorted Indices & Query DSL

Sorted indices enable range queries and text search. Add them alongside regular hash indices:

```java
Catalog<Event> catalog = Catalog.of(Event.class)
    .named("events")
    .data(List.of(
        new Event("Champions League Final", "Soccer",
            new Venue("Wembley", "London")),
        new Event("El Clasico", "Soccer",
            new Venue("Camp Nou", "Barcelona")),
        new Event("NBA Playoffs Game 7", "Basketball",
            new Venue("MSG", "New York"))
    ))
    .index("by-sport").by(Event::sport)
    .indexSorted("by-name").by(Event::name, Function.identity())
    .build();

Andersoni andersoni = Andersoni.builder().build();
andersoni.register(catalog);
andersoni.start();

// Equality search (hash index)
List<?> soccer = andersoni.search("events", "by-sport", "Soccer");
// → [Champions League Final, El Clasico]

// Text search (sorted index)
List<?> champions = andersoni.query("events", "by-name")
    .startsWith("Champions");
// → [Champions League Final]

List<?> finals = andersoni.query("events", "by-name")
    .endsWith("Final");
// → [Champions League Final]

List<?> league = andersoni.query("events", "by-name")
    .contains("League");
// → [Champions League Final]

andersoni.stop();
```

See [[Query DSL]] for the complete list of query operations including `between`, `greaterThan`, `lessThan`, and more.

## With Compound Queries & Multi-Key Indices

> **Since 1.5.0**

Compound queries let you filter across multiple indices at once. Multi-key indices let a single item appear under multiple keys (e.g., all ancestor categories in a tree):

```java
record Category(String id, String name, List<String> ancestorIds) {}
record Publication(String id, String country, Category category,
    String organizer, LocalDate publishDate) {}

Catalog<Publication> catalog = Catalog.of(Publication.class)
    .named("publications")
    .data(List.of(pub1, pub2, pub3))
    .index("by-country").by(Publication::country, Function.identity())
    .indexMulti("by-category").by(pub -> pub.category().ancestorIds())
    .index("by-organizer").by(Publication::organizer, Function.identity())
    .indexSorted("by-publish-date").by(
        Publication::publishDate, Function.identity())
    .build();

Andersoni andersoni = Andersoni.builder().nodeId("local-node").build();
andersoni.register(catalog);
andersoni.start();

// Compound query: country + category ancestor + organizer + date range
List<Publication> results = andersoni
    .compound("publications", Publication.class)
    .where("by-country").equalTo("AR")
    .and("by-category").equalTo("cat-2")       // Sports ancestor
    .and("by-organizer").equalTo("ORG-1")
    .and("by-publish-date").between(
        LocalDate.of(2026, 1, 1),
        LocalDate.of(2026, 3, 31))
    .execute();

andersoni.stop();
```

See [[Query DSL#compound-queries]] for the full compound query reference.

## With Graph Indexes

> **Since 1.5.0**

Graph indexes navigate entity relationships and pre-compute composite keys. They keep indexing logic out of the domain model:

```java
record Country(String code) {}
record Organizer(Country country) {}
record Event(String name, String categoryPath, List<Organizer> organizers) {}

Catalog<Event> catalog = Catalog.of(Event.class)
    .named("events")
    .data(List.of(
        new Event("Final", "deportes/futbol",
            List.of(new Organizer(new Country("AR")))),
        new Event("Concert", "musica/rock",
            List.of(new Organizer(new Country("AR")))),
        new Event("Expo", "tecnologia",
            List.of(new Organizer(new Country("MX"))))
    ))
    .indexGraph("by-country-category")
        .traverseMany("country", Event::organizers,
            org -> org.country().code())
        .traversePath("category", "/", Event::categoryPath)
        .hotpath("country", "category")
        .done()
    .build();

Andersoni andersoni = Andersoni.builder().build();
andersoni.register(catalog);
andersoni.start();

// All events in AR
catalog.graphQuery()
    .where("country").eq("AR")
    .execute();
// → [Final, Concert]

// AR + top category "deportes" (matches deportes/futbol, deportes/basket, etc.)
catalog.graphQuery()
    .where("country").eq("AR")
    .and("category").eq("deportes")
    .execute();
// → [Final]

// AR + specific subcategory
catalog.graphQuery()
    .where("country").eq("AR")
    .and("category").eq("deportes/futbol")
    .execute();
// → [Final]

andersoni.stop();
```

See [[Graph Index]] for traversal types, hotpaths, the query planner, and performance benchmarks.

## Next Steps

- [[Core Concepts]] — understand the architecture
- [[The Catalog DSL]] — full builder reference
- [[Query DSL]] — range queries and text search
- [[Graph Index]] — graph-based composite indexes
- [[Spring Boot Integration]] — auto-configuration with Spring Boot
