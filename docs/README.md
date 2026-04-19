# Dina Documentation

Dina is a Java virtual machine for digital-life / genetic-programming experiments. A `Machine` executes many small programs on a shared heap; programs can fork, mutate, and be reclaimed under configurable policies. An interactive shell observes and controls the machine, and optionally snapshots state to an embedded HSQLDB database.

This directory is the human-facing manual. For an AI-agent quick-reference, see [`../CLAUDE.md`](../CLAUDE.md).

## Start here

- [`architecture.md`](architecture.md) — module graph, runtime model, extension chains
- [`build-and-run.md`](build-and-run.md) — prerequisites, Maven commands, running with each instruction set
- [`configuration.md`](configuration.md) — YAML config reference (randomizer, reclaimer, instruction-set)

## Reference

- [`shell-commands.md`](shell-commands.md) — every built-in and extension command
- [`database.md`](database.md) — HSQLDB schema, snapshotting, querying
- [`extension-points.md`](extension-points.md) — adding commands, instructions, randomizers, reclaimers, and machine extensions

## Per-module

- [`modules/commons.md`](modules/commons.md) — DI facade, SPI, shared utilities
- [`modules/dina-core.md`](modules/dina-core.md) — Machine, Heap, Program, extension model
- [`modules/dina-is-is1.md`](modules/dina-is-is1.md) — register-based instruction set
- [`modules/dina-is-is2.md`](modules/dina-is-is2.md) — stack + energy instruction set
- [`modules/dina-sh.md`](modules/dina-sh.md) — shell, commands, sub-extensions
- [`modules/dina-db.md`](modules/dina-db.md) — HSQLDB persistence
- [`modules/dina-main.md`](modules/dina-main.md) — assembly and entry point

## Glossary

- **Program** — a running organism: a region of `Heap` bytes, an instruction pointer, registers, and runtime counters (cycles, forks, faults, energy, entropy).
- **Cell** — a contiguous allocation on the `Heap` owned by one program.
- **Instruction Set (IS)** — a pluggable 0–255 opcode map; currently IS1 and IS2 ship in-tree.
- **Randomizer** — a strategy that perturbs instructions or the instruction pointer (BitFlip, Fade, Shift, Shuffle, Nop).
- **Reclaimer** — a heap garbage-collection policy (Immediate, Cumulative, FaultAging, ComparatorBased).
- **Extension (Machine)** — a filter in the Execute / Launch / Kill / Reclaim chain.
- **Extension (Context)** — a per-shell object attached to the `Context`, reachable by type.
- **Snapshot** — a row group in the `program` table recording every running program at a moment in time.
