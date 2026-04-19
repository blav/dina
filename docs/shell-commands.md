# Shell Commands

The REPL dispatches each line to a `Command` registered in `CommandsRegistry`. Commands are contributed by Guice modules, so the effective command set depends on which modules are on the classpath. The `dina-main` assembly includes all of them.

## Core (`dina-sh`)

| Command | Purpose | Source |
|---|---|---|
| `help`, `h` | List every registered command with description. | `us.actar.dina.sh.commands.Help` |
| `pause` | Pause machine execution. | `.../Pause` |
| `resume` | Resume execution. | `.../Resume` |
| `exit`, `quit` | Terminate the application. | `.../Exit` |
| `stats` | Print machine counters (heap usage, program count, totals). | `.../Stats` |
| `dump` | Dump program and heap state to stdout. | `.../Dump` |
| `clear` | Clear the terminal. | `.../Clear` |

Unknown input is handled by `Error`, which prints a message and leaves the shell running.

## Alias (`dina-sh/alias`)

User-defined command macros. Resolved by `AliasExtension` before command lookup in `Main#main`.

| Command | Purpose |
|---|---|
| `alias-add <name> <expansion...>` | Define an alias. |
| `alias-remove <name>` | Remove an alias. |
| `alias-list` | List all aliases. |

## Debug (`dina-sh/debug`)

Per-instruction tracing via `DebugExtension` inserting into the Execute chain.

| Command | Purpose |
|---|---|
| `debug-start` | Enable debug tracing. |
| `debug-stop` | Disable it. |

## Profiler (`dina-sh/profiler`)

Collects aggregate instruction-group counters via `ProfilerExtension`.

| Command | Purpose |
|---|---|
| `profiler-start` | Begin sampling. |
| `profiler-stop` | Stop sampling. |
| `profiler-dump` | Print the current profile. |

## Coupling (`dina-sh/coupling`)

Tracks inter-program interactions (shared reads/writes) via `Coupling`.

| Command | Purpose |
|---|---|
| `coupling-dump` | Print the coupling matrix. |

## Database (`dina-db`)

Requires `db-open` before any other `db-*` command.

| Command | Purpose |
|---|---|
| `db-open <name>` | Open or create an HSQLDB at `~/.dina/hsqldb/<name>`; creates `program`, `snapshot`, and the `snapshot_id` sequence on first use. |
| `db-close` | Close the connection. |
| `db-snapshot` | Record all live programs into the `program` table under a new `snapshot.id`. |
| `db-select <sql>` | Parse a SQL-like query with `jsqlparser` and render results as an ASCII table. |
| `db-clear` | Truncate all snapshots. |
| `db-option <key> <value>` | Set an option (e.g. compact-on-close). |

See [`database.md`](database.md) for the schema and example queries.

## Adding a command

See [`extension-points.md`](extension-points.md#adding-a-shell-command).
