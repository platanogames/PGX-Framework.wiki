# PGXInventory

Component-based add/remove/stack/transfer with slot and weight limits.

<!-- pgx-docs:guide-pgxinventory -->
## Plugin architecture

[Español](ES-Plugin-PGXInventory) · [All plugins](Public-Plugin-Matrix).

Component-based add/remove/stack/transfer with slot and weight limits.

PGXInventory: 2 declared modules and 1 enabled plugin dependency in its descriptor. This is not an execution order.

```mermaid
flowchart LR
  accTitle: Architecture of PGXInventory
  accDescr: PGXInventory: 2 declared modules and 1 enabled plugin dependency in its descriptor. This is not an execution order.
  P["PGXInventory"]
  M0["PGXInventoryRuntime"]
  P -->|Runtime| M0
  M1["PGXInventoryEditor"]
  P -->|Editor| M1
  D0["PGXCore"]
  P -. requires .-> D0
```

[Open full SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxinventory.svg) · [Mermaid source](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxinventory.mmd).

Solid lines: declared modules and their Unreal types. Dotted lines: plugin dependencies. Not an execution order.

| Module | Type | Descriptor phase |
|---|---|---|
| `PGXInventoryRuntime` | Runtime | Default |
| `PGXInventoryEditor` | Editor | PostEngineInit |

Plugin dependencies: `PGXCore`.

**Candidate scope.** No persistence, replication, equipment or global coordination.

### Entry points

- `UPGXInventorySubsystem` — `Plugins/PGXInventory/Source/PGXInventoryRuntime/Public/PGXInventorySubsystem.h`
- `UPGXInventoryComponent` — `Plugins/PGXInventory/Source/PGXInventoryRuntime/Public/PGXInventoryComponent.h`
- `UPGXInventoryBlueprintLibrary` — `Plugins/PGXInventory/Source/PGXInventoryRuntime/Public/PGXInventoryBlueprintLibrary.h`

Candidate documentation does not replace the published v0.1.1 download.
<!-- /pgx-docs:guide-pgxinventory -->
