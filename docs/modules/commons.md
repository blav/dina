# Module: commons

Shared utilities and the DI bootstrap. Has no dependencies on other dina modules and is safe to import from every module.

## Purpose

- Expose a single aggregated Guice `Injector` to the rest of the project.
- Define the `ModuleSupplier` SPI that modules use to contribute bindings.
- Provide a handful of small interfaces and helpers (chain-of-responsibility, disposable, profiler, polymorphic type resolver).

## Key types

| Class | Role |
|---|---|
| `Injector` | Static facade. Aggregates every `ModuleSupplier` discovered via `ServiceLoader` into one Guice injector. Used by every other module. |
| `ModuleSupplier` | SPI. Each module ships one; registered in `META-INF/services/us.actar.commons.ModuleSupplier`. |
| `Chain<T>` | Minimal chain-of-responsibility helper. Used by the machine extension chains. |
| `Disposable` | Marker for resources with lifecycle. Used by DB connections, tracing sinks, etc. |
| `Profiler` | Lightweight counter / timing helper shared by the `profiler` extension and internal instrumentation. |
| `MapTypeResolver` | Jackson `TypeIdResolver` that consults an injected `Map<String, Class<?>>`. Used to make YAML tags (`!<is1>`, `!<fade>`, `!<immediate>`) routable through DI-bound maps. |

## Dependencies

- Guice 4.1 + multibindings
- Jackson YAML + databind

No dependency on any other dina module. `commons` is the base of the dependency graph.

## Notes for contributors

- Do not introduce a dependency on `dina-core` here. Common code must remain reusable by modules that predate the VM (or stand alongside it).
- When adding a new polymorphic YAML point, prefer `MapTypeResolver` over inventing a bespoke resolver.
