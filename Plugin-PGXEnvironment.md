# PGXEnvironment

Zones, authored seeds, thresholds, severity and modifiers.

<!-- pgx-docs:guide-pgxenvironment -->
## Plugin architecture

[Español](ES-Plugin-PGXEnvironment) · [All plugins](Public-Plugin-Matrix).

Zones, authored seeds, thresholds, severity and modifiers.

PGXEnvironment: 1 declared module and 1 enabled plugin dependency in its descriptor. This is not an execution order.

```mermaid
flowchart LR
  accTitle: Architecture of PGXEnvironment
  accDescr: PGXEnvironment: 1 declared module and 1 enabled plugin dependency in its descriptor. This is not an execution order.
  P["PGXEnvironment"]
  M0["PGXEnvironmentRuntime"]
  P -->|Runtime| M0
  D0["PGXCore"]
  P -. requires .-> D0
```

[Open full SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxenvironment.svg) · [Mermaid source](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxenvironment.mmd).

Solid lines: declared modules and their Unreal types. Dotted lines: plugin dependencies. Not an execution order.

| Module | Type | Descriptor phase |
|---|---|---|
| `PGXEnvironmentRuntime` | Runtime | Default |

Plugin dependencies: `PGXCore`.

**Candidate scope.** Limited editor and Blueprint facade coverage.

### Entry points

- `UPGXEnvironmentSubsystem` — `Plugins/PGXEnvironment/Source/PGXEnvironmentRuntime/Public/PGXEnvironmentSubsystem.h`
- `UPGXEnvironmentBlueprintLibrary` — `Plugins/PGXEnvironment/Source/PGXEnvironmentRuntime/Public/PGXEnvironmentBlueprintLibrary.h`
- `UPGXEnvironmentTestUtility` — `Plugins/PGXEnvironment/Source/PGXEnvironmentRuntime/Public/PGXEnvironmentTestUtility.h`

Source guide for **PGX v0.2.0 Development Preview**. Check the release files and validation boundary for your engine patch.
<!-- /pgx-docs:guide-pgxenvironment -->
