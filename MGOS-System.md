# PGXMGOS

PGXMGOS observes Unreal garbage-collection behavior and presents diagnostic
evidence about snapshots, baselines, class health and incidents.

<!-- pgx-docs:guide-pgxmgos -->
## Plugin architecture

[Español](ES-MGOS-System) · [All plugins](Public-Plugin-Matrix).

Garbage-collection observation, snapshots, baselines, class health and incidents.

PGXMGOS: 2 declared modules and 1 enabled plugin dependency in its descriptor. This is not an execution order.

```mermaid
flowchart LR
  accTitle: Architecture of PGXMGOS
  accDescr: PGXMGOS: 2 declared modules and 1 enabled plugin dependency in its descriptor. This is not an execution order.
  P["PGXMGOS"]
  M0["PGXMGOSRuntime"]
  P -->|Runtime| M0
  M1["PGXMGOSEditor"]
  P -->|Editor| M1
  D0["PGXCore"]
  P -. requires .-> D0
```

[Open full SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxmgos.svg) · [Mermaid source](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxmgos.mmd).

Solid lines: declared modules and their Unreal types. Dotted lines: plugin dependencies. Not an execution order.

| Module | Type | Descriptor phase |
|---|---|---|
| `PGXMGOSRuntime` | Runtime | Default |
| `PGXMGOSEditor` | Editor | Default |

Plugin dependencies: `PGXCore`.

**Candidate scope.** Observation does not replace engine profiling.

### Entry points

- `UPGXGCObserverSubsystem` — `Plugins/PGXMGOS/Source/PGXMGOSRuntime/Public/PGXGCObserverSubsystem.h`
- `UPGXMGOSBlueprintLibrary` — `Plugins/PGXMGOS/Source/PGXMGOSRuntime/Public/PGXMGOSBlueprintLibrary.h`
- `UPGXMGOSTestUtility` — `Plugins/PGXMGOS/Source/PGXMGOSRuntime/Public/PGXMGOSTestUtility.h`

Source guide for **PGX v0.2.0 Development Preview**. Check the release files and validation boundary for your engine patch.
<!-- /pgx-docs:guide-pgxmgos -->

## Modules

- `PGXMGOSRuntime`
- `PGXMGOSEditor`

The runtime subsystem performs observation and exposes query and control
operations. Projects configure it through observer assets and can use Blueprint
queries or native delegates. The editor module provides an inspector.

MGOS is an observer, not a replacement garbage collector. It has no direct
runtime dependency on the other feature systems.
