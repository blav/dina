# Module: dina-db

Embedded HSQLDB persistence for machine snapshots. Contributes `db-*` shell commands and a `Context.Extension` that owns the pooled JDBC connection.

## Purpose

- Let users capture series of snapshots of running programs.
- Provide a SQL-like query surface over the snapshot history.
- Keep the database optional: nothing in `dina-core` or the instruction sets knows this module exists.

## Key types

| Class | Role |
|---|---|
| `DatabaseModule` | Guice module. Disables C3P0 logging; binds commands and the extension. |
| `DatabaseExtension` | `Context.Extension` owning the C3P0 connection pool. |
| `DatabaseOpen` | `db-open <name>` — opens/creates the HSQLDB file set; creates tables on first use. |
| `DatabaseClose` | `db-close` — releases the pool. |
| `DatabaseSnapshot` | `db-snapshot` — writes all live programs under a new `snapshot.id`. |
| `DatabaseSelect` | `db-select <sql>` — parses with `jsqlparser` 1.1, renders with `asciitable` 0.3.2. |
| `DatabaseClear` | `db-clear` — truncates all snapshots. |
| `DatabaseOption` | `db-option` — set connection/HSQLDB tunables. |
| `Schema` | Placeholder for future schema definition. |

## Schema

See [`../database.md`](../database.md). Summary:

- `snapshot(id PK, timestamp)`
- `program(snapshot, id, parent, ip, forks, faults, position, size, cycles, skipped, energy, entropy, code CLOB, hash VARCHAR(16), PK (snapshot, id))`
- Sequence `snapshot_id` for snapshot ids.

## Storage layout

Default directory: `~/.dina/hsqldb/` (from `Utils.getSubPath("hsqldb")`). `db-open <name>` creates / opens the file set `<name>.script`, `<name>.data`, `<name>.lobs`, `<name>.properties`.

## Dependencies

- `commons`, `dina-core`, `dina-sh`
- HSQLDB 2.4.0
- C3P0 0.9.1.2
- jsqlparser 1.1
- asciitable 0.3.2

## DI / discovery

Registered via `META-INF/services/us.actar.commons.ModuleSupplier`. Because `dina-main` depends on `dina-db`, the `db-*` commands are available in the assembled runtime without any further wiring.

## Caveats

- No migrations. Schema changes require dropping the file set or running DDL manually.
- HSQLDB file set must be moved atomically; partial copies corrupt the database.
