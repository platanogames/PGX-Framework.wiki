# PGXLoading

PGXLoading owns loading presentation, visual strategies, progress, streaming and
level-flow coordination.

<!-- pgx-docs:guide-pgxloading -->
## Plugin architecture

[Español](ES-Loading-System) · [All plugins](Public-Plugin-Matrix).

Loading presentation, visual strategies, level flow, streaming and progress.

PGXLoading: 2 declared modules and 1 enabled plugin dependency in its descriptor. This is not an execution order.

```mermaid
flowchart LR
  accTitle: Architecture of PGXLoading
  accDescr: PGXLoading: 2 declared modules and 1 enabled plugin dependency in its descriptor. This is not an execution order.
  P["PGXLoading"]
  M0["PGXLoadingRuntime"]
  P -->|Runtime| M0
  M1["PGXLoadingEditor"]
  P -->|Editor| M1
  D0["PGXCore"]
  P -. requires .-> D0
```

[Open full SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxloading.svg) · [Mermaid source](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxloading.mmd).

Solid lines: declared modules and their Unreal types. Dotted lines: plugin dependencies. Not an execution order.

| Module | Type | Descriptor phase |
|---|---|---|
| `PGXLoadingRuntime` | Runtime | Default |
| `PGXLoadingEditor` | Editor | Default |

Plugin dependencies: `PGXCore`.

**Candidate scope.** Packaged-target coverage remains open.

### Entry points

- `UPGXLevelFlowSubsystem` — `Plugins/PGXLoading/Source/PGXLoadingRuntime/Public/PGXLevelFlowSubsystem.h`
- `UPGXLoadingSubsystem` — `Plugins/PGXLoading/Source/PGXLoadingRuntime/Public/PGXLoadingSubsystem.h`
- `UPGXLevelFlowBlueprintLibrary` — `Plugins/PGXLoading/Source/PGXLoadingRuntime/Public/PGXLevelFlowBlueprintLibrary.h`

Source guide for **PGX v0.2.0 Development Preview**. Check the release files and validation boundary for your engine patch.
<!-- /pgx-docs:guide-pgxloading -->

## Modules

- `PGXLoadingRuntime`
- `PGXLoadingEditor`

## Extension points

- loading strategy base classes;
- loading widget and viewport overlay management;
- level-flow actor/subsystem;
- profiles, configuration and settings;
- Blueprint libraries and delegates.

The subsystem can observe PSO progress and exchange temporary GameFlow state
requests through Core messages. The current public source does not establish a
World Partition integration claim.
