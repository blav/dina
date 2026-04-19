# Extension Points

Dina is built around a handful of small plugin interfaces. Adding functionality usually means: implement an interface, bind it in a Guice module, and — if discovery is needed — list your `ModuleSupplier` in `META-INF/services`.

## Discovery: `ModuleSupplier`

`us.actar.commons.ModuleSupplier` is a Java SPI. Each module ships one:

```
src/main/resources/META-INF/services/us.actar.commons.ModuleSupplier
```

containing the fully-qualified class name of its supplier (e.g. `us.actar.dina.DinaCore`). `Injector#get` aggregates all suppliers on the classpath into a single root injector. You don't need to touch any central wiring file — adding a module to the dependency list is enough.

## Adding a shell command

1. Implement `us.actar.dina.sh.Command` (extend one of the existing commands for reference — e.g. `Help`).
2. In your Guice module, bind it by name into the commands `MapBinder`:

   ```java
   MapBinder<String, Command> commands =
       MapBinder.newMapBinder(binder(), String.class, Command.class);
   commands.addBinding("my-command").to(MyCommand.class);
   ```

3. Optional: override `Command#getCompletions(name)` to contribute JLine tab-completion nodes.

## Adding a context extension

`Context.Extension` instances are reachable by type from any command via `context.getExtension(MyExt.class)`. Used for alias state, profiler counters, debug toggles, DB connection, etc.

1. Implement `Context.Extension`.
2. Bind in your module:

   ```java
   CommandsRegistry.bindExtension(binder(), MyExt.class);
   ```

3. Retrieve from a command:

   ```java
   MyExt ext = context.getExtension(MyExt.class);
   ```

## Adding a machine extension

Machine extensions intercept Execute / Launch / Kill / Reclaim events. `TraceForks` and `TraceReclaims` are minimal examples.

1. Implement `us.actar.dina.Extension` and return the chain phase you care about.
2. Bind via `ExtensionsModule` (use a `Multibinder<Extension>`):

   ```java
   Multibinder<Extension> exts = Multibinder.newSetBinder(binder(), Extension.class);
   exts.addBinding().to(MyExtension.class);
   ```

Order is Guice's binding order; if sequencing matters, bind all extensions in one module.

## Adding an instruction (IS1 or IS2)

1. Create a subclass of the IS's base instruction (e.g. `us.actar.dina.is.is1.Base`) with a `run(Machine, Program)` method.
2. Expose it as an `InstructionFactory` and register an opcode in the corresponding `IS*Config`.
3. If needed, add a value to the `IS*InstructionGroup` enum so per-group randomizers work.
4. Add a mnemonic so it can appear in `bootstraps:` YAML lists.

Reference classes:

- IS1 instructions: `dina-is-is1/src/main/java/us/actar/dina/is/is1/`
- IS1 registry: `IS1Config` (32 opcodes across 14 groups).
- IS2 instructions: `dina-is-is2/src/main/java/us/actar/dina/is/is2/`
- IS2 registry: `IS2Config` (50+ opcodes, includes energy cost map).

## Adding a randomizer

1. Subclass `us.actar.dina.Randomizer` (for top-level) or `us.actar.dina.RegisterRandomizer` (per-instruction).
2. Bind a name → class entry in the randomizer map inside your module.
3. Reference the new tag (`!<my-rnd>`) from YAML.

Existing implementations to model after: `dina-core/src/main/java/us/actar/dina/randomizers/{BitFlip,Fade,Shift,Shuffle,Nop}.java`.

## Adding a reclaimer

1. Subclass `us.actar.dina.HeapReclaimer`.
2. Bind a name → class entry in the reclaimer map.
3. Reference from YAML: `reclaimer.name: my-reclaimer`.

Existing implementations: `dina-core/src/main/java/us/actar/dina/reclaimers/{ImmediatePenalty,CumulativePenalty,FaultAgingPenalty,ComparatorBasedPenalty}.java`.

## Adding an instruction set

1. Create a new module (e.g. `dina-is-is3`) depending on `dina-core`.
2. Subclass `InstructionSetConfig` (see `IS1Config`) and declare opcodes, a `Registers` subclass, default randomizers, and bootstrap code.
3. Register a Jackson type id (`!<is3>`) in your Guice module via the map consumed by `InstructionSetConfigTypeResolver`.
4. Add a `ModuleSupplier` in `META-INF/services`.
5. Depend on the new module from `dina-main` and reference `instruction-set: !<is3>` in YAML.
