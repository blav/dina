# Module: dina-main

The executable assembly. Pulls every runtime module onto the classpath and hosts `Main`, the single entry point.

## Purpose

- Depend on `dina-is-is1`, `dina-is-is2`, `dina-db`, and `dina-sh` so the resulting classpath has every module's `ModuleSupplier`, commands, and instruction sets available.
- Provide `us.actar.dina.Main` — the startup sequence.

## Entry point

`us.actar.dina.Main#main` in `dina-main/src/main/java/us/actar/dina/Main.java:36`.

Steps:

1. Build a Jackson YAML `ObjectMapper` (non-null property inclusion).
2. Resolve the config resource: first CLI arg, else `sample-config-is1.yaml`.
3. Deserialize into `Config` and construct `Machine`.
4. Create a `MainLoop` and run it on a single-thread executor.
5. Build a JLine terminal with:
   - a `TreeCompleter` aggregated from every registered command's `getCompletions`,
   - a history file at `~/.dina/history` (via `Utils.getBasePath`),
   - incremental history mode.
6. Open a `Context` (try-with-resources).
7. REPL loop:
   - read a line with the green `dina> ` prompt,
   - resolve aliases through `AliasExtension`,
   - dispatch to the command from `CommandsRegistry`, falling back to `Error` if unknown,
   - exit when the command returns `false`.
8. Shut down the executor.

## Dependencies

- `dina-is-is1`, `dina-is-is2` — instruction sets.
- `dina-db` — persistence.
- `dina-sh` — REPL and commands.

Transitively this pulls `dina-core` and `commons`.

## Build / run

Configured for `exec-maven-plugin`:

```bash
mvn -f dina-main/pom.xml exec:java
mvn -f dina-main/pom.xml exec:java -Dexec.args="sample-config-is2.yaml"
```

See [`../build-and-run.md`](../build-and-run.md).

## Notes

- The CLI takes at most one positional argument — the classpath-relative config resource name. Multi-arg invocations fall back to the default.
- History file and DB directory live under `~/.dina/`.
