# PGXColony

Survivor registry, handles, configuration and tags.

<!-- pgx-docs:guide-pgxcolony -->
## Plugin architecture

[Español](ES-Plugin-PGXColony) · [All plugins](Public-Plugin-Matrix).

Survivor registry, handles, configuration and tags.

PGXColony: 1 declared module and 1 enabled plugin dependency in its descriptor. This is not an execution order.

```mermaid
flowchart LR
  accTitle: Architecture of PGXColony
  accDescr: PGXColony: 1 declared module and 1 enabled plugin dependency in its descriptor. This is not an execution order.
  P["PGXColony"]
  M0["PGXColonyRuntime"]
  P -->|Runtime| M0
  D0["PGXCore"]
  P -. requires .-> D0
```

[Open full SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxcolony.svg) · [Mermaid source](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxcolony.mmd).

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

Source guide for **PGX v0.2.0 Development Preview**. Check the release files and validation boundary for your engine patch.
<!-- /pgx-docs:guide-pgxcolony -->
