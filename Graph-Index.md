# Graph Index

> **Since 1.5.0**

Graph indexes navigate entity relationships and pre-compute composite keys via hotpaths for O(1) lookups. They keep indexing logic out of the domain model — the entity declares its relationships, the engine generates the keys.

## The Problem

Consider a multi-tenant application where publications belong to events, events have countries, and publications have category paths. To search "all publications in Argentina under sports/football," you need a composite key crossing multiple entities:

```
Publication → Event → Country (code: "AR")
Publication → Category (path: "deportes/futbol")
```

Without graph indexes, you'd generate these composite keys manually in the domain model:

```java
// Domain model polluted with indexing logic
public List<String> countryCategoryPathKeys() {
    String country = events.getFirst().country().code();
    String[] segments = categoryPath.split("/");
    List<String> keys = new ArrayList<>();
    StringBuilder sb = new StringBuilder();
    for (String seg : segments) {
        if (sb.length() > 0) sb.append('/');
        sb.append(seg);
        keys.add(country + "::" + sb);
    }
    return keys;
}
```

Graph indexes solve this declaratively.

## Defining a Graph Index

```java
Catalog<Publication> catalog = Catalog.of(Publication.class)
    .named("publications")
    .loadWith(() -> repository.findAll())
    .indexGraph("by-country-category")
        .traverseMany("country", Publication::events,
            event -> event.country().code())
        .traversePath("category", "/", Publication::categoryPath)
        .hotpath("country", "category")
        .done()
    .build();
```

A graph index has three parts:
1. **Traversals** — named navigation paths from the root entity to a value
2. **Hotpaths** — which traversal combinations to pre-compute as `CompositeKey` entries
3. **Safety limits** — maximum keys per item to prevent combinatorial explosion

## Traversal Types

### Simple Traversal

Extracts a single value from the root entity.

```java
.traverse("slug", Publication::slug)
```

Produces one value per item. If the result is `null`, the item is excluded from hotpaths that include this traversal.

### Fan-Out Traversal

Navigates a one-to-many relationship, producing multiple distinct values.

```java
.traverseMany("country", Publication::events,
    event -> event.country().code())
```

For a publication with events in AR and MX, produces `{"AR", "MX"}`. Values are automatically deduplicated. Null elements in the collection and null extracted values are skipped.

### Path Traversal

Splits a path string by a separator and generates prefix keys at every segment level. Match is always by **complete segments** (not arbitrary string prefix).

```java
.traversePath("category", "/", Publication::categoryPath)
```

For `"deportes/futbol/liga"`, produces `{"deportes", "deportes/futbol", "deportes/futbol/liga"}`.

Empty segments from leading/trailing/consecutive separators are filtered out. `"/deportes//futbol/"` produces `{"deportes", "deportes/futbol"}`.

## Hotpaths

A hotpath declares which traversals to combine into pre-computed composite keys. The order defines the left-to-right prefix order — like a composite B-tree index in a relational database.

```java
.hotpath("country", "category")
```

For an item with `country → {"AR", "MX"}` and `categoryPath → "deportes/futbol"`:

| Generated Key | Purpose |
|---|---|
| `CompositeKey("AR")` | Prefix: country only |
| `CompositeKey("MX")` | Prefix: country only |
| `CompositeKey("AR", "deportes")` | Country + top category |
| `CompositeKey("AR", "deportes/futbol")` | Country + full path |
| `CompositeKey("MX", "deportes")` | Country + top category |
| `CompositeKey("MX", "deportes/futbol")` | Country + full path |

Prefix keys are generated automatically — this enables progressive drill-down queries using the same index.

### Multiple Hotpaths

A single graph index can declare multiple hotpaths:

```java
.indexGraph("by-country-category-organizer")
    .traverseMany("country", Publication::events, e -> e.country().code())
    .traversePath("category", "/", Publication::categoryPath)
    .traverse("organizer", Publication::mainOrganizerId)
    .hotpath("country", "category")
    .hotpath("country", "organizer")
    .done()
```

All hotpaths contribute to a single `Map<Object, List<T>>`. Overlapping prefix keys are naturally deduplicated.

## Querying

The `graphQuery()` DSL accepts conditions by traversal field name. The **query planner** automatically selects the best hotpath based on longest usable prefix:

```java
// All publications in AR
catalog.graphQuery()
    .where("country").eq("AR")
    .execute();

// AR + top category (matches deportes/futbol, deportes/basket, etc.)
catalog.graphQuery()
    .where("country").eq("AR")
    .and("category").eq("deportes")
    .execute();

// AR + specific subcategory
catalog.graphQuery()
    .where("country").eq("AR")
    .and("category").eq("deportes/futbol")
    .execute();
```

For path fields, `eq("deportes")` matches all items whose category path starts with "deportes" at the segment level — because the engine pre-generated `CompositeKey("AR", "deportes")` as a prefix key for every item under "deportes/\*".

### How the Planner Works

1. Collects query conditions as field-value pairs
2. For each hotpath in each graph index, computes the **longest usable prefix** — contiguous fields from the left that have `eq` conditions
3. Picks the hotpath with the highest field coverage
4. Builds the `CompositeKey` and performs a HashMap lookup (O(1))
5. If conditions reference fields not covered by any hotpath, throws `UnsupportedOperationException`

The planner does **not** silently degrade to a full scan. If you query by fields that no hotpath covers, you get an explicit error telling you to define the right index.

## Safety Limits

To prevent combinatorial explosion when fan-out traversals produce many values:

```java
.indexGraph("by-country-category")
    .traverseMany("country", Publication::events, e -> e.country().code())
    .traversePath("category", "/", Publication::categoryPath)
    .hotpath("country", "category")
    .maxKeysPerItem(50)  // default: 100
    .done()
```

If any item generates more keys than the limit during indexation, `IndexKeyLimitExceededException` is thrown immediately. This is fail-fast in all environments including production.

## Null Handling

- If a traversal returns null or empty, **prefix keys for prior fields in the hotpath are still generated**
- Example: hotpath `("country", "category")`, item has `country="AR"` but `categoryPath=null` → `CompositeKey("AR")` is generated, but no 2-field keys
- Fan-out: null elements in the collection are skipped; null extracted values are skipped
- Path: null or empty string produces no values

## Mixing with Other Index Types

Graph indexes coexist with all other index types:

```java
Catalog.of(Publication.class)
    .named("publications")
    .loadWith(loader)
    .index("by-slug").by(Publication::slug, Function.identity())
    .indexMulti("by-category").by(pub -> pub.category().ancestorIds())
    .indexGraph("by-country-category")
        .traverseMany("country", Publication::events,
            event -> event.country().code())
        .traversePath("category", "/", Publication::categoryPath)
        .hotpath("country", "category")
        .done()
    .build();

// Each index type has its own query API
catalog.search("by-slug", "my-event");                    // regular
catalog.search("by-category", categoryId);                // multi-key
catalog.graphQuery().where("country").eq("AR").execute();  // graph
catalog.compound().where("by-slug").equalTo("x").execute(); // compound
```

## Performance

Benchmarked with 10,000 publications, 10 countries, 5 categories x 10 subcategories, ~2 events per publication:

| Metric | Graph Index | indexMulti (manual keys) |
|---|---|---|
| Indexation time | ~23 ms | ~7 ms |
| Keys generated | 560 unique, ~57K entries | — |
| Memory | ~564 KB | — |

| Query | Graph Index | indexMulti |
|---|---|---|
| Country only | ~729 ns | ~34 ns |
| Country + top category | ~605 ns | ~146 ns |
| Country + full path | ~303 ns | — |

The query planner overhead is ~500-700ns per query (hotpath selection + CompositeKey construction). The actual HashMap lookup is identical. All queries remain sub-microsecond.

**When to use graph indexes:** when index keys cross entity relationships and you want to keep indexing logic out of the domain model. For simple single-field indexes, regular `index()` or `indexMulti()` is faster.

## Complexity

| Operation | Complexity |
|---|---|
| Bootstrap (indexing) | O(n x h x f x d) — n items, h hotpaths, f fan-out, d path depth |
| Query with hotpath | **O(1)** — HashMap get |
| Query planner selection | O(g x h) — g graph indexes, h hotpaths |
