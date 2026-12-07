# SGII Parquet Schema

SGII stores each snapshot scan as an immutable Apache Parquet file. The
canonical writer and reader are implemented in
[`internal/inventory/parquet.go`](internal/inventory/parquet.go).

## Current schema

Current SGII Parquet files contain 13 columns in the order below. All fields
are required in the Arrow schema even when their logical value is an empty
string, zero, `false`, or an empty JSON object.

| Position | Column | Arrow / Parquet type | Description |
| ---: | --- | --- | --- |
| 0 | `bucket` | UTF-8 string / `BYTE_ARRAY (STRING)` | Original source bucket name. A snapshot bucket name is not substituted. |
| 1 | `raw_key` | UTF-8 string / `BYTE_ARRAY (STRING)` | Complete S3 object key. |
| 2 | `object_path` | UTF-8 string / `BYTE_ARRAY (STRING)` | Prefix through the final `/`, including that slash; empty when the key has no slash. |
| 3 | `object_key` | UTF-8 string / `BYTE_ARRAY (STRING)` | Final key component after the last `/`; the complete key when there is no slash. |
| 4 | `version_id` | UTF-8 string / `BYTE_ARRAY (STRING)` | S3 version ID. SGII refuses unsupported empty or `null` identities before publishing. |
| 5 | `kind` | UTF-8 string / `BYTE_ARRAY (STRING)` | `version` or `delete-marker`. |
| 6 | `size` | signed 64-bit integer / `INT64` | Version size in bytes. Delete markers use zero. |
| 7 | `last_modified` | UTF-8 string / `BYTE_ARRAY (STRING)` | RFC3339 timestamp with optional fractional seconds, normalized to UTC. |
| 8 | `etag` | UTF-8 string / `BYTE_ARRAY (STRING)` | S3 ETag, including any quotation marks returned by S3. Empty for delete markers. |
| 9 | `is_latest` | Boolean / `BOOLEAN` | Whether this entry is the latest version or delete marker for the key at scan time. |
| 10 | `scan_time` | UTF-8 string / `BYTE_ARRAY (STRING)` | UTC RFC3339 timestamp at which SGII wrote the scan. The value is shared by every row in the file. |
| 11 | `metadata` | UTF-8 string / `BYTE_ARRAY (STRING)` | JSON object containing S3 user metadata, or `null`/`{}` when not collected. |
| 12 | `tags` | UTF-8 string / `BYTE_ARRAY (STRING)` | JSON object containing S3 object tags, or `null`/`{}` when not collected. |

The Parquet file does not contain a file-level schema version. Consumers must
validate the exact column order and types rather than relying on position
alone.

## Row identity and ordering

An immutable row is identified by:

```text
bucket + raw_key + version_id
```

Rows are sorted by `bucket`, `raw_key`, and `version_id` before they are
written. `kind`, timestamps, ETag, size, metadata, and tags describe that
specific version or delete marker.

A key can have multiple rows. Consumers that need the current view should
select `is_latest = true` and then exclude `kind = "delete-marker"`. Selecting
only `is_latest = true` includes current deletions.

## Metadata and tags

`metadata` and `tags` are JSON-encoded strings, not Parquet map or struct
columns. Both have `map[string]string` semantics and must be decoded before
being sent to a destination that has native object/map support. For example:

```json
{"content-type":"text/plain","project":"example"}
```

SGII collects these values only when `sgi snap --include-metadata` and/or
`--include-tags` is supplied. Their requests may be partially unsuccessful:
the row remains present and the affected value is `null` or `{}`. Downstream clients
that require complete values can optionally use `HeadObject` and
`GetObjectTagging` with the row's bucket, key, and version ID.

## Legacy 11-column files

SGII files written before metadata and tag enrichment have the same first 11
columns, ending with `scan_time`. The Go reader accepts 11- and 13-column
files, but rejects other column counts and unexpected names. Consumers should
treat missing `metadata` and `tags` columns as empty values.

## Manifest relationship

A Parquet file is usually addressed by a manifest's
`last_committed.parquet_key`. The key is relative to the database bucket in
which the manifest is stored. The manifest also identifies the source bucket
and the read-only snapshot bucket:

- `source.name`: source bucket represented by each Parquet row's `bucket`
- `last_committed.name`: snapshot bucket whose point-in-time versions were
  enumerated
- `last_committed.parquet_key`: inventory file stored in the database bucket
- `last_committed.rows`: expected number of rows
- `last_committed.checksum`: SHA-256 checksum of the Parquet bytes

For incremental `between` scans, the Parquet file contains changes in the
snapshot window, not a complete bucket inventory. Do not concatenate a
between-scan file with a baseline while expecting duplicate-free current
state; process row identities and delete markers deliberately.
