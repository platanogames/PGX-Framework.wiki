# PGXPSO

PGXPSO manages data-driven Pipeline State Object warm-up.

<!-- pgx-docs:guide-pgxpso -->
## Plugin architecture

[Español](ES-PSO-System) · [All plugins](Public-Plugin-Matrix).

Data-driven PSO warm-up, batching, deduplication, recording/export and contextual activation.

PGXPSO: 2 declared modules and 1 enabled plugin dependency in its descriptor. This is not an execution order.

```mermaid
flowchart LR
  accTitle: Architecture of PGXPSO
  accDescr: PGXPSO: 2 declared modules and 1 enabled plugin dependency in its descriptor. This is not an execution order.
  P["PGXPSO"]
  M0["PGXPSORuntime"]
  P -->|Runtime| M0
  M1["PGXPSOEditor"]
  P -->|Editor| M1
  D0["PGXCore"]
  P -. requires .-> D0
```

[Open full SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxpso.svg) · [Mermaid source](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxpso.mmd).

Solid lines: declared modules and their Unreal types. Dotted lines: plugin dependencies. Not an execution order.

| Module | Type | Descriptor phase |
|---|---|---|
| `PGXPSORuntime` | Runtime | Default |
| `PGXPSOEditor` | Editor | Default |

Plugin dependencies: `PGXCore`.

**Candidate scope.** Platform-specific pipelines require project validation.

### Entry points

- `UPGXPSOSubsystem` — `Plugins/PGXPSO/Source/PGXPSORuntime/Public/PGXPSOSubsystem.h`
- `UPGXPSOBlueprintLibrary` — `Plugins/PGXPSO/Source/PGXPSORuntime/Public/PGXPSOBlueprintLibrary.h`
- `UPGXPSOTestUtility` — `Plugins/PGXPSO/Source/PGXPSORuntime/Public/PGXPSOTestUtility.h`

Source guide for **PGX v0.2.0 Development Preview**. Check the release files and validation boundary for your engine patch.
<!-- /pgx-docs:guide-pgxpso -->

## Modules

- `PGXPSORuntime`
- `PGXPSOEditor`

## Responsibilities

- warm-up entries and configuration;
- batching and deduplication;
- contextual activation through Gameplay Tags;
- progress/state/completion delegates and messages;
- recording and export workflows;
- editor inspection.

PGXPSO can react to GameFlow bridge messages and publish progress for Loading
without a direct runtime dependency on either plugin.
