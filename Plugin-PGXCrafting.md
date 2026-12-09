# PGXCrafting

Recipe registry, validation, simulation and job lifecycle.

<!-- pgx-docs:guide-pgxcrafting -->
## Plugin architecture

[Español](ES-Plugin-PGXCrafting) · [All plugins](Public-Plugin-Matrix).

Recipe registry, validation, simulation and job lifecycle.

PGXCrafting: 2 declared modules and 1 enabled plugin dependency in its descriptor. This is not an execution order.

```mermaid
flowchart LR
  accTitle: Architecture of PGXCrafting
  accDescr: PGXCrafting: 2 declared modules and 1 enabled plugin dependency in its descriptor. This is not an execution order.
  P["PGXCrafting"]
  M0["PGXCraftingRuntime"]
  P -->|Runtime| M0
  M1["PGXCraftingEditor"]
  P -->|Editor| M1
  D0["PGXCore"]
  P -. requires .-> D0
```

[Open full SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxcrafting.svg) · [Mermaid source](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxcrafting.mmd).

Solid lines: declared modules and their Unreal types. Dotted lines: plugin dependencies. Not an execution order.

| Module | Type | Descriptor phase |
|---|---|---|
| `PGXCraftingRuntime` | Runtime | Default |
| `PGXCraftingEditor` | Editor | Default |

Plugin dependencies: `PGXCore`.

**Candidate scope.** Does not mutate inventory or produce gameplay outputs.

### Entry points

- `UPGXCraftingSubsystem` — `Plugins/PGXCrafting/Source/PGXCraftingRuntime/Public/PGXCraftingSubsystem.h`
- `UPGXCraftingBlueprintLibrary` — `Plugins/PGXCrafting/Source/PGXCraftingRuntime/Public/PGXCraftingBlueprintLibrary.h`

Source guide for **PGX v0.2.0 Development Preview**. Check the release files and validation boundary for your engine patch.
<!-- /pgx-docs:guide-pgxcrafting -->
