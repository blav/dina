# Module: dina-is-is1

Instruction Set 1: a register-based architecture with four registers (R0–R3) and 32 opcodes across 14 groups. The default instruction set used when no config file is specified.

## Purpose

- Define `IS1Config`, `IS1Registers`, the `IS1InstructionGroup` enum, and concrete `Instruction` implementations.
- Register itself as the `!<is1>` YAML tag.
- Ship a sample config: `src/main/resources/sample-config-is1.yaml`.

## Register model

Four general-purpose registers: **R0, R1, R2, R3**. No stack.

## Instruction groups

From `IS1InstructionGroup`:

- `NOP` — no-op
- `LABEL` — four label variants (targets for `FIND_*`)
- `FIND` — forward / backward search for a matching label into a register (8 variants)
- `SUBSTRACT` — subtract register into register
- `INCREMENT` — increment variants (x2)
- `ALLOC` — allocate a new heap cell
- `ADD` — add register into register
- `DECREMENT` — decrement variants (x3)
- `READ` — read byte from heap
- `WRITE` — write byte to heap
- `IF` — `if_null` / `if_not_null` conditional skip
- `FORK` — spawn a child program
- `GOTO` — forward / backward jump variants (8 variants)

Implementation classes live under `src/main/java/us/actar/dina/is/is1/`.

## Semantics

- Programs execute linearly; `label`/`find`/`goto` encode control flow.
- `fork` splits a program, copying the code region and resuming the child at IP 0 (subject to the configured randomizer).
- `alloc` creates a new heap cell owned by the program.
- `read`/`write` manipulate bytes on the heap.

## Configuration (`sample-config-is1.yaml`)

Defaults:

- `memory: 100000`
- `reclaimer.name: immediate` with high/low thresholds 0.75 / 0.70
- `ip-randomizer: !<fade>` with probability 10, distance 5
- Per-group randomizers (INCREMENT, DECREMENT, …) using `!<shift>`
- A single bootstrap program seeded with a self-replicating label/find/fork/copy loop

See [`../configuration.md`](../configuration.md) for the full schema.

## Dependencies

- `commons`, `dina-core`

## DI

- `IS1Module` binds `!<is1>` → `IS1Config` in the instruction-set type map.
- Registered via `META-INF/services/us.actar.commons.ModuleSupplier`.

## Compare to IS2

IS1 is simpler and cheaper per-cycle but has no economy: programs run as long as the reclaimer tolerates them. IS2 adds a stack and an energy budget. See [`dina-is-is2.md`](dina-is-is2.md).
