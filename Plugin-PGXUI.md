# PGXUI

Screen-stack, notification and widget-pool state services.

<!-- pgx-docs:guide-pgxui -->
## Plugin architecture

[Español](ES-Plugin-PGXUI) · [All plugins](Public-Plugin-Matrix).

Screen-stack, notification and widget-pool state services.

PGXUI: 2 declared modules and 1 enabled plugin dependency in its descriptor. This is not an execution order.

```mermaid
flowchart LR
  accTitle: Architecture of PGXUI
  accDescr: PGXUI: 2 declared modules and 1 enabled plugin dependency in its descriptor. This is not an execution order.
  P["PGXUI"]
  M0["PGXUIRuntime"]
  P -->|Runtime| M0
  M1["PGXUIEditor"]
  P -->|Editor| M1
  D0["PGXCore"]
  P -. requires .-> D0
```

[Open full SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxui.svg) · [Mermaid source](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxui.mmd).

Solid lines: declared modules and their Unreal types. Dotted lines: plugin dependencies. Not an execution order.

| Module | Type | Descriptor phase |
|---|---|---|
| `PGXUIRuntime` | Runtime | Default |
| `PGXUIEditor` | Editor | Default |

Plugin dependencies: `PGXCore`.

**Candidate scope.** Does not automatically instantiate or present UMG widgets.

### Entry points

- `UPGXUISubsystem` — `Plugins/PGXUI/Source/PGXUIRuntime/Public/PGXUISubsystem.h`
- `UPGXUIBlueprintLibrary` — `Plugins/PGXUI/Source/PGXUIRuntime/Public/PGXUIBlueprintLibrary.h`
- `UPGXUITestUtility` — `Plugins/PGXUI/Source/PGXUIRuntime/Public/PGXUITestUtility.h`

Source guide for **PGX v0.2.0 Development Preview**. Check the release files and validation boundary for your engine patch.
<!-- /pgx-docs:guide-pgxui -->
