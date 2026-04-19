# CLAUDE.md

Quick-reference for AI agents working in this repository. Humans should start with [`docs/README.md`](docs/README.md).

## What this project is

Dina is a Java digital-life / artificial-life virtual machine. It runs small "programs" (self-replicating organisms) on a simulated heap, with pluggable instruction sets, randomized mutation, and heap reclamation policies. An interactive JLine shell drives the machine and can snapshot execution state to an embedded HSQLDB database.

- Language: Java 1.8
- Build: Maven multi-module (`mvn -v` required)
- DI: Google Guice 4.1, auto-discovered via `java.util.ServiceLoader` (SPI interface `us.actar.commons.ModuleSupplier`)
- Config: YAML via Jackson (polymorphic, tagged `!<is1>`, `!<is2>`, etc.)
- Shell: JLine 3
- Persistence: HSQLDB + C3P0

## Module map

```
commons         → DI facade, SPI loader, utility interfaces (no dina deps)
dina-core       → Machine, Heap, Program, InstructionSet, Randomizer, Reclaimer, Extension (depends on commons)
dina-is-is1     → Instruction Set 1 (register-based, 4 regs) (depends on dina-core)
dina-is-is2     → Instruction Set 2 (stack+registers, energy model) (depends on dina-core)
dina-sh         → Interactive shell, built-in commands, alias/debug/profiler/coupling extensions (depends on dina-core)
dina-db         → HSQLDB snapshot persistence + `db-*` shell commands (depends on dina-sh, dina-core)
dina-main       → Assembly module, `Main.java` entry point, default config selection
```

See [`docs/architecture.md`](docs/architecture.md) for the dependency graph and control flow.

## Entry point

`us.actar.dina.Main#main` at `dina-main/src/main/java/us/actar/dina/Main.java:36`.

Behavior:
1. Reads YAML config from classpath (default `sample-config-is1.yaml`; single CLI arg overrides).
2. Instantiates `Machine` with the config.
3. Starts `MainLoop` on a single-thread executor.
4. Opens a JLine terminal, installs tab completion from `CommandsRegistry`, and enters the REPL.
5. On each line: resolves aliases (`AliasExtension`), looks up the command, runs it; `false` return exits the loop.

Default history file: `~/.dina/history`. Default DB directory: `~/.dina/hsqldb/` (resolved via `Utils.getSubPath`).

## Build and run

```bash
mvn clean package                                      # build all modules
mvn -f dina-main/pom.xml exec:java                     # run with IS1 (default)
mvn -f dina-main/pom.xml exec:java -Dexec.args="sample-config-is2.yaml"  # run with IS2
```

Tests: Surefire runs `**/Test*.java`, tag `slow` excluded. There are currently no test classes in the tree.

## Key conventions

- **Source style**: spaces before parentheses in method calls (`new Machine (config)`). Match the surrounding style when editing.
- **DI wiring**: each module that needs to be discovered provides a `ModuleSupplier` class and registers it in `src/main/resources/META-INF/services/us.actar.commons.ModuleSupplier`. `Injector.get()` aggregates them.
- **Commands**: register by binding into `CommandsRegistry`'s `MapBinder<String, Command>` inside a Guice module. Tab completion is derived from `Command#getCompletions`.
- **Extensions** (on `Context`): implement `Context.Extension` and bind via `CommandsRegistry#bindExtension`. Retrieve at runtime with `context.getExtension(MyExt.class)`.
- **Machine extensions**: chains for Execute / Launch / Kill / Reclaim — implement `us.actar.dina.Extension` and bind via `ExtensionsModule`.
- **Instruction sets**: add a new IS module by subclassing `InstructionSetConfig` and registering a Jackson type id (`!<myis>`) in an `InstructionSetConfigTypeResolver` contribution.
- **Randomizers / reclaimers**: named via YAML `name:` field, resolved through factory maps bound in `DinaCore`.

## Where to look for common tasks

| Task | Start at |
|---|---|
| Add a shell command | `dina-sh/src/main/java/us/actar/dina/sh/commands/` + its Guice module |
| Add an IS1/IS2 instruction | `dina-is-is*/…/instructions/` + register in `IS*Config` |
| Change VM semantics | `dina-core/src/main/java/us/actar/dina/Machine.java` |
| Add a mutation strategy | `dina-core/.../randomizers/` |
| Add a reclamation policy | `dina-core/.../reclaimers/` |
| Add a DB column | `DatabaseOpen#createTables` + `DatabaseSnapshot` + `DatabaseSelect` projection |
| Change startup / config loading | `dina-main/.../Main.java` |

## Dev-branch note

The designated branch for AI-assisted changes is `claude/add-documentation-acECg`. Do not push elsewhere without explicit instruction.

## Further reading

- [`docs/README.md`](docs/README.md) — documentation index
- [`docs/architecture.md`](docs/architecture.md) — architecture & data flow
- [`docs/configuration.md`](docs/configuration.md) — YAML config reference
- [`docs/shell-commands.md`](docs/shell-commands.md) — command reference
- [`docs/database.md`](docs/database.md) — HSQLDB schema
- [`docs/extension-points.md`](docs/extension-points.md) — how to extend the system
- [`docs/modules/`](docs/modules/) — per-module docs
