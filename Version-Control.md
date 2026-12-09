# PGXVersionControl

PGXVersionControl is an editor-only layer over Unreal Source Control.

<!-- pgx-docs:guide-pgxversioncontrol -->
## Plugin architecture

[Español](ES-Version-Control) · [All plugins](Public-Plugin-Matrix).

Unreal Source Control overlay for changelists, tags/templates, validation and inspection.

PGXVersionControl: 1 declared module and 1 enabled plugin dependency in its descriptor. This is not an execution order.

```mermaid
flowchart LR
  accTitle: Architecture of PGXVersionControl
  accDescr: PGXVersionControl: 1 declared module and 1 enabled plugin dependency in its descriptor. This is not an execution order.
  P["PGXVersionControl"]
  M0["PGXVersionControlEditor"]
  P -->|Editor| M0
  D0["PGXCore"]
  P -. requires .-> D0
```

[Open full SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxversioncontrol.svg) · [Mermaid source](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxversioncontrol.mmd).

Solid lines: declared modules and their Unreal types. Dotted lines: plugin dependencies. Not an execution order.

| Module | Type | Descriptor phase |
|---|---|---|
| `PGXVersionControlEditor` | Editor | Default |

Plugin dependencies: `PGXCore`.

**Candidate scope.** Provider behavior depends on the active Unreal source-control integration.

### Entry points

- `UPGXSourceControlSubsystem` — `Plugins/PGXVersionControl/Source/PGXVersionControlEditor/Public/PGXSourceControlSubsystem.h`
- `UPGXVersionControlSettings` — `Plugins/PGXVersionControl/Source/PGXVersionControlEditor/Public/PGXVersionControlSettings.h`

Source guide for **PGX v0.2.0 Development Preview**. Check the release files and validation boundary for your engine patch.
<!-- /pgx-docs:guide-pgxversioncontrol -->

## Module

- `PGXVersionControlEditor`

It provides changelist-oriented workflows, tags/templates, validation, settings
and an inspector. Its public API includes the source-control subsystem, settings,
result types and a change delegate.

The plugin does not replace the active Unreal source-control provider. Repository
credentials and provider configuration remain outside PGX.
