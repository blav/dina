# Module: dina-core

The virtual machine: heap, programs, instructions, mutation, reclamation, and the extension chains that everything else plugs into.

## Purpose

- Define `Machine`, `Heap`, `Program`, `InstructionSet`, `Randomizer`, `HeapReclaimer`, and the `Extension` chain interface.
- Provide the Jackson `Config` root that YAML deserializes into.
- Supply a default set of randomizers, reclaimers, and machine extensions.

## Key types

### VM core

| Class | Role |
|---|---|
| `Machine` | Top-level VM. Owns `Heap`, `InstructionSet`, the list of `Program`s, and the four extension chains (Execute / Launch / Kill / Reclaim). |
| `Program` | One organism: owning `Cell`, IS-specific `Registers`, IP, and counters (`cycles`, `forks`, `faults`, `skipped`, `energy`, `generation`). |
| `Heap` | Byte-addressed memory with `Cell` allocation. |
| `Cell` | A contiguous heap allocation associated with a `Program`. |
| `Instruction` / `InstructionFactory` | Opcode interface and factory binding. |
| `InstructionSet` | 0–255 opcode slots. |
| `Registers` | Abstract; IS1 and IS2 provide subclasses. |
| `Metrics` | Shannon entropy and 16-char content hash of a program's code. |
| `Fault` | Exception thrown by faulting instructions (bad address, energy depletion, etc.). |
| `Factory<T>` | Small generic factory interface reused by pluggable components. |

### Configuration

| Class | Role |
|---|---|
| `Config` | YAML root: `randomizer`, `memory`, `reclaimer`, `instruction-set`. |
| `InstructionSetConfig` | Abstract base for pluggable instruction sets (IS1, IS2, …). |
| `InstructionSetConfigTypeResolver` | Jackson resolver for `!<is1>`, `!<is2>`, etc. |

### Randomization

`Randomizer`, `RandomizerDefault`, `RegisterRandomizer`, plus `randomizers/{BitFlip,Fade,Shift,Shuffle,Nop}.java`. Strategies are named and bound in `DinaCore` so they can be selected from YAML.

### Heap reclamation

`HeapReclaimer` plus `reclaimers/{ImmediatePenalty,CumulativePenalty,FaultAgingPenalty,ComparatorBasedPenalty}.java`. Selected via `reclaimer.name` in YAML.

### Extensions framework

`Extension` is the machine-side plugin interface. Built-ins in `extensions/`:

- `ExtensionsModule` — Guice multibinder wiring.
- `TraceForks` — logs every launch.
- `TraceReclaims` — logs every reclamation.

### DI

| Class | Role |
|---|---|
| `DinaCore` | `ModuleSupplier` for this module. Registers the default randomizers, reclaimers, and extension bindings. |

## Dependencies

- `commons`
- Guice, Jackson

## Extending

See [`../extension-points.md`](../extension-points.md) for the practical recipes (add an instruction, randomizer, reclaimer, or machine extension).
