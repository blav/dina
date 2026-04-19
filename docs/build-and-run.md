# Build and Run

## Prerequisites

- JDK 1.8 or newer (project `source`/`target` is 1.8; see root `pom.xml:26`).
- Maven 3.3+.
- A terminal with ANSI support (the shell uses JLine and colored prompts).

## Build

```bash
mvn clean package
```

This builds all seven modules in dependency order. Artifacts land in each module's `target/`. `dina-main` is the assembly you actually run.

## Run

### Default (IS1)

```bash
mvn -f dina-main/pom.xml exec:java
```

This uses `sample-config-is1.yaml` from the `dina-is-is1` classpath resources.

### IS2

```bash
mvn -f dina-main/pom.xml exec:java -Dexec.args="sample-config-is2.yaml"
```

The single CLI argument is a classpath resource name, so both shipped configs are reachable without file paths.

### Custom config

Place a YAML file on the classpath (e.g. add it under `dina-main/src/main/resources/`) and pass its name. See [`configuration.md`](configuration.md) for the schema.

## Shell session

Once running, you are at `dina>`:

```
Enter a command (h for help)
dina> help
dina> resume
dina> stats
dina> pause
dina> dump
dina> db-open mydb
dina> db-snapshot
dina> db-select SELECT id, cycles, entropy FROM program WHERE snapshot = 1
dina> exit
```

See [`shell-commands.md`](shell-commands.md) for the full list.

## Persistent files

Created on first use under `~/.dina/`:

- `history` — JLine REPL history.
- `hsqldb/<name>.*` — HSQLDB files when you run `db-open <name>`.

## Tests

```bash
mvn test
```

Surefire runs `**/Test*.java` and excludes tag `slow`. No test classes ship in the tree today.

## IDE notes

- Enable annotation processing is **not** required.
- The `.gitignore` excludes `.idea/`, `*.iml`, and `target/`.
- The build uses `maven-compiler-plugin` 3.7.0 and `maven-surefire-plugin` 2.20.1.
