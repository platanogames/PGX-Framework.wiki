# PGXSpawn

Actor spawning, pooling, request lifecycle, budgets and spawn-wave bookkeeping.

<!-- pgx-docs:guide-pgxspawn -->
## Plugin architecture

[Español](ES-Plugin-PGXSpawn) · [All plugins](Public-Plugin-Matrix).

Actor spawning, pooling, request lifecycle, budgets and spawn-wave bookkeeping.

PGXSpawn: 2 declared modules and 1 enabled plugin dependency in its descriptor. This is not an execution order.

```mermaid
flowchart LR
  accTitle: Architecture of PGXSpawn
  accDescr: PGXSpawn: 2 declared modules and 1 enabled plugin dependency in its descriptor. This is not an execution order.
  P["PGXSpawn"]
  M0["PGXSpawnRuntime"]
  P -->|Runtime| M0
  M1["PGXSpawnEditor"]
  P -->|Editor| M1
  D0["PGXCore"]
  P -. requires .-> D0
```

[Open full SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxspawn.svg) · [Mermaid source](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxspawn.mmd).

Solid lines: declared modules and their Unreal types. Dotted lines: plugin dependencies. Not an execution order.

| Module | Type | Descriptor phase |
|---|---|---|
| `PGXSpawnRuntime` | Runtime | Default |
| `PGXSpawnEditor` | Editor | Default |

Plugin dependencies: `PGXCore`.

**Candidate scope.** Volume registration, spawn-point selection and several conditions are incomplete.

### Entry points

- `UPGXSpawnSubsystem` — `Plugins/PGXSpawn/Source/PGXSpawnRuntime/Public/PGXSpawnSubsystem.h`
- `UPGXSpawnBlueprintLibrary` — `Plugins/PGXSpawn/Source/PGXSpawnRuntime/Public/UPGXSpawnBlueprintLibrary.h`
- `UPGXSpawnSettings` — `Plugins/PGXSpawn/Source/PGXSpawnRuntime/Public/PGXSpawnSettings.h`

Source guide for **PGX v0.2.0 Development Preview**. Check the release files and validation boundary for your engine patch.
<!-- /pgx-docs:guide-pgxspawn -->
