# Snapshot Persistence

A `SnapshotStore` persists serialized snapshots so that new or restarting nodes can restore data without hitting the database. This provides fast cold-start recovery and reduces load on the data source.

## How It Works

1. **On refresh (leader):** after building a new snapshot, the leader serializes the data and saves it to the store
2. **On bootstrap (any node):** before calling the DataLoader, the node tries to load from the SnapshotStore
3. **On sync event:** when receiving a RefreshEvent from another node, try loading the snapshot first, fall back to DataLoader
4. **On every reconciliation pass:** each node compares the store's hash (via `describe`) with the hash it last applied and repairs drift — see [[Cluster Self-Healing]]

### Requirements

Snapshot persistence requires a `SnapshotSerializer<T>` on the catalog:

```java
Catalog.of(Event.class)
    .named("events")
    .loadWith(loader)
    .serializer(new EventSnapshotSerializer())   // Required for snapshot persistence
    .build();
```

Without a serializer, the SnapshotStore is silently skipped.

### `describe`: metadata without download

> **Available on `main` after 1.11.0**

```java
Optional<SnapshotMetadata> describe(String catalogName);   // catalogName, hash, version, createdAt
```

The reconciliation loop calls `describe` on every pass, so it must be cheap.
The bundled stores override it: S3 issues a `HeadObject` and reads the user
metadata headers; the filesystem store reads only the file header. The
default implementation delegates to `load` and discards the bytes — correct
for any custom store, but a full download per catalog per node per interval.
Override it in your own store. `Optional.empty()` means "no snapshot", exactly
as in `load`; an S3 object lacking the metadata headers is reported as absent
so the leader re-uploads it.

---

## S3 Snapshot Store

Stores serialized data and metadata in S3-compatible storage (AWS S3, MinIO, LocalStack).

### Dependency

```xml
<dependency>
  <groupId>io.github.waabox</groupId>
  <artifactId>andersoni-snapshot-s3</artifactId>
  <version>1.11.0</version>
</dependency>
```

### Usage

```java
S3SnapshotConfig config = S3SnapshotConfig.builder()
    .bucket("my-bucket")
    .region(Region.US_EAST_1)
    .prefix("andersoni/")               // default
    .s3Client(s3Client)                 // optional, creates default if omitted
    .build();

S3SnapshotStore store = new S3SnapshotStore(config);
```

### Configuration

| Property | Default | Description |
|---|---|---|
| `bucket` | *required* | S3 bucket name |
| `region` | *required* | AWS region |
| `prefix` | `andersoni/` | Key prefix for all snapshots |
| `s3Client` | auto-created | Custom S3Client (for MinIO, LocalStack, etc.) |

### Storage Layout

```
s3://my-bucket/andersoni/events/snapshot.dat
```

Metadata stored as S3 user metadata headers:
- `x-amz-meta-hash` — SHA-256 hash of the data
- `x-amz-meta-version` — snapshot version number
- `x-amz-meta-created-at` — ISO-8601 timestamp
- `x-amz-meta-catalog-name` — catalog name

### Integrity Verification

> **Since 1.11.0**

On load, the store recomputes the SHA-256 of the downloaded bytes and compares
it against the stored `x-amz-meta-hash`. On a mismatch it logs a warning and
returns empty, so the caller falls back to the `DataLoader` — exactly the path
taken when no snapshot exists. It never throws: a corrupt or truncated object
degrades a cold start, it does not fail it. This closes the case where a
corruption that still deserialized would otherwise be served as valid data and,
because the node's own metadata hash still matched, be treated as converged.

The stored hash is the SHA-256 of the bytes actually written (not a separately
computed value), so it is self-consistent by construction. If this check fires
on a snapshot you know is intact, suspect a non-deterministic
`SnapshotSerializer` rather than storage corruption — see
[[Correctness & Guarantees#hash-computation|Hash Computation]].

### MinIO / LocalStack

For S3-compatible services, provide a custom `S3Client`:

```java
S3Client s3Client = S3Client.builder()
    .endpointOverride(URI.create("http://minio:9000"))
    .credentialsProvider(StaticCredentialsProvider.create(
        AwsBasicCredentials.create("minioadmin", "minioadmin")))
    .region(Region.US_EAST_1)
    .forcePathStyle(true)       // Required for MinIO
    .build();
```

---

## Filesystem Snapshot Store

Stores snapshots on the local filesystem. Intended for development and testing only.

### Dependency

```xml
<dependency>
  <groupId>io.github.waabox</groupId>
  <artifactId>andersoni-snapshot-fs</artifactId>
  <version>1.11.0</version>
</dependency>
```

### Usage

```java
FileSystemSnapshotStore store = new FileSystemSnapshotStore(
    Path.of("/var/data/andersoni-snapshots")
);
```

### Storage Layout

> **Changed in 1.11.0:** metadata and data are now one file, not two.

```
/var/data/andersoni-snapshots/
  └── events/
      └── snapshot.bin          # metadata header + blank line + serialized data
```

The file is a `key=value` metadata header, a blank line, then the raw
serialized bytes:
```
hash=abc123...
version=5
createdAt=2026-02-17T10:30:00Z

<raw serialized data bytes>
```

Snapshots written by earlier versions (a separate `snapshot.dat` +
`snapshot.meta`) are still readable; the next `save()` migrates the catalog to
the single-file layout and removes the old files.

### Atomic Writes

Metadata and data live in the same file so a snapshot can never be committed
half-written. The file is written to a uniquely named temporary path and then
moved into place with a single atomic rename. A crash mid-write leaves the
previous snapshot intact, and a concurrent reader observes either the old
snapshot or the new one in full — never one snapshot's data paired with
another's metadata, which the earlier two-file layout (two separate renames)
allowed.

### Limitations

- Not suitable for multi-node deployments (each node sees only its own filesystem)
- No automatic cleanup of old snapshots
