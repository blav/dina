# Module: dina-is-is2

Instruction Set 2: a richer architecture that adds a value stack and a per-program **energy** budget on top of the IS1-style register model.

## Purpose

- Define `IS2Config`, `IS2Registers`, `IS2InstructionGroup`, and 50+ concrete instructions.
- Register itself as the `!<is2>` YAML tag.
- Ship `src/main/resources/sample-config-is2.yaml` using the energy model and the `fault-aging` reclaimer.

## Register model

Named registers (S, D, V, …) plus a value stack whose size is set by `stack-size` in YAML. The extra state supports push/pop/dup/drop/swap and combined ops like `read_s_write_d`.

## Instruction groups

A superset of the IS1 groups plus:

- `PUSH`, `POP`, `DUP`, `DROP`, `SWAP` — stack operations
- `PUSH_N` — push an immediate constant
- `INCREMENT_R`, `DECREMENT_R` — register-selected inc/dec
- `READ_S_WRITE_D` — combined load/store
- `RESET`
- `FAULT` — explicit fault trigger (also raised on energy depletion)

Implementations live under `src/main/java/us/actar/dina/is/is2/`.

## Energy model

Each program holds an `energy` counter:

- Starts at `energy.initial` (configured per IS2 config).
- Gains `energy.gain-per-cycle` per tick.
- Each executed instruction deducts `energy.per-instruction[OP]`.
- Reaching zero raises a `Fault`. Paired with `reclaimer.name: fault-aging`, this creates selection pressure toward efficient programs.

## Configuration (`sample-config-is2.yaml`)

Highlights:

- `stack-size: 10`
- `reclaimer.name: fault-aging`
- Per-instruction energy costs (FORK is expensive; NOP is cheap)
- `ip-randomizer: !<fade>`
- A bootstrap program that uses the stack

## Dependencies

- `commons`, `dina-core`

## DI

- `IS2Module` binds `!<is2>` → `IS2Config` in the instruction-set type map.
- Registered via `META-INF/services/us.actar.commons.ModuleSupplier`.

## When to use

- Use IS1 for simplicity and lower per-cycle cost.
- Use IS2 when you want energy-based selection pressure, stack-oriented programs, or to experiment with fault-aging reclamation.
