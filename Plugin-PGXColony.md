# PGXColony

Survivor registry, handles, configuration and tags.

<!-- pgx-docs:guide-pgxcolony -->
## Plugin architecture

[Español](es/Plugin-PGXColony) · [All plugins](Public-Plugin-Matrix).

Survivor registry, handles, configuration and tags.

PGXColony: 1 declared modules and 1 enabled plugin dependencies in its descriptor. This is not an execution order.

```mermaid
flowchart LR
  accTitle: Architecture of PGXColony
  accDescr: PGXColony: 1 declared modules and 1 enabled plugin dependencies in its descriptor. This is not an execution order.
  P["PGXColony"]
  M0["PGXColonyRuntime"]
  P -->|Runtime| M0
  D0["PGXCore"]
  P -. requires .-> D0
```

[Open full SVG](diagrams/en/pgxcolony.svg) · [Mermaid source](diagrams/en/pgxcolony.mmd).

Solid lines: declared modules and their Unreal types. Dotted lines: plugin dependencies. Not an execution order.

| Module | Type | Descriptor phase |
|---|---|---|
| `PGXColonyRuntime` | Runtime | Default |

Plugin dependencies: `PGXCore`.

**Candidate scope.** No settlement simulation, policy, needs or jobs.

### Entry points

- `UPGXColonySubsystem` — `Plugins/PGXColony/Source/PGXColonyRuntime/Public/PGXColonySubsystem.h`
- `UPGXColonyTestUtility` — `Plugins/PGXColony/Source/PGXColonyRuntime/Public/PGXColonyTestUtility.h`
- `UPGXColonySettings` — `Plugins/PGXColony/Source/PGXColonyRuntime/Public/PGXColonySettings.h`

Candidate documentation does not replace the published v0.1.1 download.
<!-- /pgx-docs:guide-pgxcolony -->
