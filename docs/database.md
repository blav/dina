# Database

`dina-db` persists machine state as a timestamped series of snapshots in an embedded HSQLDB file. Connections are pooled with C3P0.

## Lifecycle

```
db-open mydb        # open or create ~/.dina/hsqldb/mydb.*
resume              # let the machine run
db-snapshot         # capture current programs
pause
db-snapshot         # another snapshot
db-select SELECT id, cycles, entropy FROM program WHERE snapshot = 2
db-close
```

Default directory: `Utils.getSubPath("hsqldb")` → `~/.dina/hsqldb/`.

## Schema

Created by `DatabaseOpen` on first open.

### `snapshot`

One row per `db-snapshot` invocation.

| Column | Type | Notes |
|---|---|---|
| `id` | INTEGER PRIMARY KEY | Generated from `snapshot_id` sequence. |
| `timestamp` | BIGINT | `System.currentTimeMillis()` at capture. |

### `program`

One row per live program, per snapshot.

| Column | Type | Description |
|---|---|---|
| `snapshot` | INTEGER | FK → `snapshot.id`. |
| `id` | INTEGER | Program id within the machine. |
| `parent` | INTEGER | Parent program id (fork ancestry). |
| `ip` | INTEGER | Instruction pointer. |
| `forks` | INTEGER | Fork count lifetime. |
| `faults` | INTEGER | Fault count lifetime. |
| `position` | INTEGER | Heap cell start offset. |
| `size` | INTEGER | Heap cell length. |
| `cycles` | INTEGER | CPU cycles executed. |
| `skipped` | INTEGER | Cycles skipped (e.g. on pause). |
| `energy` | INTEGER | IS2 energy; 0 / unused in IS1. |
| `entropy` | DOUBLE | Shannon entropy of the code bytes. |
| `code` | CLOB | Disassembled mnemonic stream. |
| `hash` | VARCHAR(16) | Content hash of the code. |
| PK | `(snapshot, id)` | |

### `snapshot_id`

HSQLDB `SEQUENCE`, auto-increment source for `snapshot.id`.

## Querying

`db-select` accepts a subset of SQL parsed by `jsqlparser` 1.1 and renders the result with `asciitable`. Examples:

```sql
SELECT id, parent, cycles, entropy, hash
FROM program
WHERE snapshot = 1
ORDER BY cycles DESC

SELECT COUNT(*) FROM program WHERE snapshot = 2 AND faults > 0

SELECT snapshot, COUNT(*) FROM program GROUP BY snapshot
```

## Options

`db-option <key> <value>` forwards to the underlying connection/HSQLDB tunable. Useful keys include compaction on close and shutdown behavior — inspect `DatabaseOption` for the supported set.

## Notes

- C3P0 logging is explicitly disabled at module init (`DatabaseModule`).
- The HSQLDB `script`/`data`/`lobs`/`properties` files must live together on the same directory; moving only one will corrupt the DB.
- No migrations ship with the project; schema changes require dropping the files or running DDL manually.
