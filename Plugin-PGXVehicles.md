# PGXVehicles

Vehicle registry and claim, park, refuel and repair state operations.

<!-- pgx-docs:guide-pgxvehicles -->
## Plugin architecture

[Español](ES-Plugin-PGXVehicles) · [All plugins](Public-Plugin-Matrix).

Vehicle registry and claim, park, refuel and repair state operations.

PGXVehicles: 2 declared modules and 1 enabled plugin dependency in its descriptor. This is not an execution order.

```mermaid
flowchart LR
  accTitle: Architecture of PGXVehicles
  accDescr: PGXVehicles: 2 declared modules and 1 enabled plugin dependency in its descriptor. This is not an execution order.
  P["PGXVehicles"]
  M0["PGXVehiclesRuntime"]
  P -->|Runtime| M0
  M1["PGXVehiclesEditor"]
  P -->|Editor| M1
  D0["PGXCore"]
  P -. requires .-> D0
```

[Open full SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxvehicles.svg) · [Mermaid source](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxvehicles.mmd).

Solid lines: declared modules and their Unreal types. Dotted lines: plugin dependencies. Not an execution order.

| Module | Type | Descriptor phase |
|---|---|---|
| `PGXVehiclesRuntime` | Runtime | Default |
| `PGXVehiclesEditor` | Editor | Default |

Plugin dependencies: `PGXCore`.

**Candidate scope.** No vehicle physics, driving or world binding.

### Entry points

- `UPGXVehiclesSubsystem` — `Plugins/PGXVehicles/Source/PGXVehiclesRuntime/Public/PGXVehiclesSubsystem.h`

Source guide for **PGX v0.2.0 Development Preview**. Check the release files and validation boundary for your engine patch.
<!-- /pgx-docs:guide-pgxvehicles -->
