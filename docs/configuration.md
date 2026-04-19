# Configuration

Dina loads a single YAML file at startup through Jackson's `YAMLFactory`. The CLI argument (if any) names a classpath resource; otherwise `sample-config-is1.yaml` is used.

Two reference configs ship in-tree:

- `dina-is-is1/src/main/resources/sample-config-is1.yaml`
- `dina-is-is2/src/main/resources/sample-config-is2.yaml`

## Top-level schema

```yaml
randomizer:       # see "Randomizer"
memory: 100000    # heap size, in bytes
reclaimer:        # see "Reclaimer"
instruction-set:  # polymorphic tag: !<is1> or !<is2>; see "Instruction sets"
```

## Randomizer

The top-level randomizer is the default PRNG source.

```yaml
randomizer:
  name: default
  seed: 0
```

`name` selects a factory bound in `DinaCore`. `default` is the only top-level option today; instruction-level randomizers (see below) have more strategies.

## Reclaimer

Heap reclamation policy. Fires when the heap crosses `thresholdHigh` and frees programs until occupancy drops to `thresholdLow`.

```yaml
reclaimer:
  name: immediate           # immediate | cumulative | fault-aging | comparator-based
  thresholdHigh: 0.75
  thresholdLow: 0.70
```

| Name | Behavior |
|---|---|
| `immediate` | Reclaim oldest / largest first on threshold. |
| `cumulative` | Accumulate penalties; evict highest penalty. |
| `fault-aging` | Penalize faulting programs, age them out. Used with IS2 energy model. |
| `comparator-based` | Pluggable comparator; evict the "worst" program by comparator. |

Implementations live in `dina-core/src/main/java/us/actar/dina/reclaimers/`.

## Instruction sets

Polymorphic. The YAML tag selects both the IS module and its specific sub-schema.

### IS1 (`!<is1>`)

```yaml
instruction-set: !<is1>
  ip-randomizer: !<fade>
    probability: 10   # 1-in-N chance of perturbation per cycle
    distance: 5       # max offset
  randomizers:        # per-instruction-group overrides
    INCREMENT: !<shift>
      probability: 200
      value: 2
  bootstraps:
    - code:
        - label0
        - find_forward_label0_into_r0
        - fork
        - ...
```

Groups are the values of `IS1InstructionGroup` (NOP, LABEL, FIND, SUBSTRACT, INCREMENT, ALLOC, ADD, DECREMENT, READ, WRITE, IF, FORK, GOTO).

### IS2 (`!<is2>`)

```yaml
instruction-set: !<is2>
  stack-size: 10
  energy:
    initial: 200
    gain-per-cycle: 10
    per-instruction:
      PUSH: 1
      POP: 1
      FORK: 50
      ...
  ip-randomizer: !<fade>
    probability: 10
    distance: 5
  randomizers:
    INCREMENT: !<shift>
      probability: 200
      value: 2
  bootstraps:
    - code:
        - ...
```

IS2 adds a value stack (`stack-size`) and an energy model: programs start with `initial` energy, gain `gain-per-cycle` per tick, and spend `per-instruction[OP]` on each executed instruction. Hitting zero triggers a `Fault`. Pair with the `fault-aging` reclaimer.

## Per-instruction randomizers

`randomizers:` maps an instruction-group name to a randomizer tag. Tags:

| Tag | Fields | Effect |
|---|---|---|
| `!<nop>` | — | No perturbation. |
| `!<bitflip>` | `probability` | Flip a random bit of the opcode. |
| `!<fade>` | `probability`, `distance` | Offset the IP or value within `±distance`. |
| `!<shift>` | `probability`, `value` | Add a fixed `value` to the register/IP. |
| `!<shuffle>` | `probability` | Replace with a random legal value. |

Implementations live in `dina-core/src/main/java/us/actar/dina/randomizers/`.

## Bootstraps

`bootstraps:` seeds programs into the heap at startup. Each entry contains a `code:` list of instruction mnemonics. Mnemonics are resolved by the instruction set — see the IS1/IS2 instruction-group enum for the canonical forms.

## Adding a new type

Each polymorphic field is resolved by a Jackson type resolver that reads a Guice-bound `Map<String, Class<?>>`. To add a new randomizer, reclaimer, or instruction set:

1. Implement the subclass.
2. Bind it by name in your module.
3. Use the new tag in YAML.

See [`extension-points.md`](extension-points.md) for walkthroughs.
