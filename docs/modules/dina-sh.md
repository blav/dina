# Module: dina-sh

Interactive shell. Provides the `Context` / `Command` abstraction, the core built-in commands, and sub-modules for aliases, debug, profiling, and coupling analysis. `dina-main`'s entry point drives this layer.

## Purpose

- Run a JLine-based REPL with tab completion and history.
- Own a `MainLoop` thread that advances the `Machine` and serializes state-change requests from the REPL.
- Provide `CommandsRegistry` as the Guice binding surface for commands and context extensions.
- Ship the core commands and four feature extensions.

## Key types

### Core

| Class | Role |
|---|---|
| `MainLoop` | Background thread owning run/pause/stop state. Advances the machine each tick. |
| `Context` | Per-session state: I/O, `LineReader`, `MainLoop`, and a map of `Context.Extension` instances addressable by type. Implements `AutoCloseable`. |
| `Command` | Abstract shell command. Provides description and `getCompletions` for tab-completion. |
| `CommandsRegistry` | Static/DI surface for contributing commands and extensions. |
| `DinaSh` | `ModuleSupplier` registering core bindings. |

### Built-in commands

Under `us.actar.dina.sh.commands`: `Help`, `Pause`, `Resume`, `Exit`, `Stats`, `Dump`, `Clear`, `Error` (catch-all).

### Sub-modules

- `alias/` — user-defined command macros (`AliasExtension`, `AliasAdd`, `AliasRemove`, `AliasList`).
- `debug/` — per-instruction tracing (`DebugExtension`, `DebugStart`, `DebugStop`).
- `profiler/` — aggregate instruction counters (`ProfilerExtension`, `ProfilerStart`, `ProfilerStop`, `ProfilerDump`).
- `coupling/` — inter-program interaction metrics (`Coupling`, `CouplingDump`).

Each sub-module ships its own Guice module and is composed into the root `DinaSh` module.

## Dependencies

- `commons`, `dina-core`
- JLine 3.21.0

## Flow

```
REPL thread             MainLoop thread
───────────             ───────────────
readLine("dina> ")  →   (ticking Machine)
  resolve alias
  lookup command
  command.run(ctx, args)
    e.g. Pause → loop.requestPause()
  next prompt             ← loop applies request on next tick
```

State transitions are serialized through `MainLoop` so the REPL never touches `Machine` directly while it is running.

## Extending

See [`../extension-points.md`](../extension-points.md) — sections "Adding a shell command" and "Adding a context extension".
