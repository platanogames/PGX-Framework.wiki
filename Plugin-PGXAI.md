# PGXAI

Agent registry and Behavior Tree dispatch/status.

<!-- pgx-docs:guide-pgxai -->
## Plugin architecture

[Español](ES-Plugin-PGXAI) · [All plugins](Public-Plugin-Matrix).

Agent registry and Behavior Tree dispatch/status.

PGXAI: 2 declared modules and 1 enabled plugin dependency in its descriptor. This is not an execution order.

```mermaid
flowchart LR
  accTitle: Architecture of PGXAI
  accDescr: PGXAI: 2 declared modules and 1 enabled plugin dependency in its descriptor. This is not an execution order.
  P["PGXAI"]
  M0["PGXAIRuntime"]
  P -->|Runtime| M0
  M1["PGXAIEditor"]
  P -->|Editor| M1
  D0["PGXCore"]
  P -. requires .-> D0
```

[Open full SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxai.svg) · [Mermaid source](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxai.mmd).

Solid lines: declared modules and their Unreal types. Dotted lines: plugin dependencies. Not an execution order.

| Module | Type | Descriptor phase |
|---|---|---|
| `PGXAIRuntime` | Runtime | Default |
| `PGXAIEditor` | Editor | Default |

Plugin dependencies: `PGXCore`.

**Candidate scope.** Perception, planning, state-machine and squad orchestration are not complete.

### Entry points

- `UPGXAISubsystem` — `Plugins/PGXAI/Source/PGXAIRuntime/Public/PGXAISubsystem.h`
- `UPGXPerceptionComponent` — `Plugins/PGXAI/Source/PGXAIRuntime/Public/PGXPerceptionComponent.h`
- `UPGXAIBlueprintLibrary` — `Plugins/PGXAI/Source/PGXAIRuntime/Public/PGXAIBlueprintLibrary.h`

Candidate documentation does not replace the published v0.1.1 download.
<!-- /pgx-docs:guide-pgxai -->
