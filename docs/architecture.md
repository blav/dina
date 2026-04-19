# Architecture

## Module dependency graph

```
                                   commons
                                      │
                                      ▼
                                  dina-core
                                 ╱    │    ╲
                                ▼     ▼     ▼
                        dina-is-is1  sh  dina-is-is2
                                      │
                                      ▼
                                   dina-db
                                      │
                                      ▼
                                  dina-main  (executable assembly)
```

`dina-main` depends transitively on every other module. `commons` and `dina-core` are framework layers with no knowledge of shells or databases. Instruction-set modules (`dina-is-is1`, `dina-is-is2`) are leaves hanging off `dina-core` and are interchangeable at runtime via YAML config.

## Runtime model

### Machine

`us.actar.dina.Machine` (in `dina-core`) owns:

- A `Heap` of configurable byte size (YAML `memory:`).
- An `InstructionSet` (0–255 opcode slots), supplied by the selected IS module.
- A list of `Program` instances — the running organisms.
- A `Randomizer` that perturbs instructions and/or the instruction pointer according to strategy.
- A `HeapReclaimer` that evicts programs when the heap fills.
- Four extension chains: **Execute**, **Launch**, **Kill**, **Reclaim**.

Each tick, the machine selects a runnable `Program`, dispatches its current opcode through the **Execute** chain (which ends at `Instruction#run`), and advances the IP. Forks go through **Launch**, faults/reclamation through **Kill** and **Reclaim**.

### Program

`us.actar.dina.Program` holds per-process state: owning `Cell`, registers (IS-specific), instruction pointer, and counters (`cycles`, `forks`, `faults`, `skipped`, `energy`, `generation`). `Metrics` computes Shannon entropy and a 16-char content hash over the program's code region; these feed snapshots and dumps.

### Instruction sets

An `InstructionSetConfig` subclass declares:
- The register model (`Registers` subclass — IS1 has R0–R3; IS2 adds a value stack and named regs).
- The opcode-to-`InstructionFactory` mapping.
- Per-instruction randomizer defaults.
- Bootstrap programs (initial code seeded into the heap).
- Optional cost model (IS2 uses per-instruction energy costs).

IS1 and IS2 are interchangeable: switching `instruction-set: !<is1>` ↔ `!<is2>` in YAML swaps the entire opcode table, register model, and bootstrap seed.

### Extension chains (`dina-core`)

Each chain is a Guice `Multibinder` of `Extension` implementations that wrap the corresponding machine event. Order is Guice-binding order. Built-in extensions include:

- `TraceForks` — logs every `Launch`.
- `TraceReclaims` — logs every `Reclaim`.

Shell sub-modules add more via `dina-sh` (e.g., profiler, coupling analyzer, debug hooks).

## Shell runtime (`dina-sh`)

- `Main` creates a `Machine` and a `MainLoop`; the loop runs on its own thread and owns the state machine (running / paused / stopped).
- The REPL thread reads a line, resolves aliases through `AliasExtension`, and dispatches via `CommandsRegistry`.
- `Context` carries the I/O streams, `MainLoop` reference, and a map of `Context.Extension` instances. Extensions are discovered via Guice and made addressable by type.
- Completion is built from each registered `Command#getCompletions` using a JLine `TreeCompleter`.

## Persistence (`dina-db`)

- `DatabaseExtension` owns a C3P0-pooled JDBC connection to a file-based HSQLDB.
- `DatabaseOpen` creates the `snapshot` and `program` tables on first use.
- `DatabaseSnapshot` writes every current program to the `program` table under a new `snapshot.id`.
- `DatabaseSelect` parses a SQL-like query through `jsqlparser` and renders results with `asciitable`.

See [`database.md`](database.md).

## Control flow (one instruction)

```
MainLoop.tick()
  └─ Machine.tick()
       ├─ pick Program
       ├─ Randomizer.perturbIP (optional)
       ├─ Execute chain:
       │     TraceForks → DebugExt → Profiler → … → Instruction.run()
       ├─ update Program counters
       └─ Reclaimer.maybeReclaim()
              └─ Reclaim chain → Kill chain (per program)
```

## Threading

One background thread runs `MainLoop`. The REPL thread communicates by enqueuing state-change requests; it does not touch `Machine` directly. Shell commands that inspect live state (`stats`, `dump`) do so via the `MainLoop` barrier.

## Dependency injection

- The `us.actar.commons.Injector` bootstraps a root Guice injector from every `ModuleSupplier` discovered via `ServiceLoader`.
- Each dina module ships a supplier under `META-INF/services/us.actar.commons.ModuleSupplier` (`DinaCore`, `IS1Module`, `IS2Module`, `DinaSh`, `DatabaseModule`, …).
- Adding a new module to the classpath is enough to register its bindings — no central wire-up file.

## Configuration loading

`Config` is a Jackson YAML POJO. Polymorphic fields (`instruction-set`, randomizers, reclaimers) use Jackson type resolvers that consult Guice-bound name → class maps, so modules register their tag at DI time.
