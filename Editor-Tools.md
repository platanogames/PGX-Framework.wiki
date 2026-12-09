# PGXEditorTools

PGXEditorTools collects the inspectors for the plugins in this release.

<!-- pgx-docs:guide-pgxeditortools -->
## Plugin architecture

[Español](ES-Editor-Tools) · [All plugins](Public-Plugin-Matrix).

Integrated editor hub and inspectors for selected systems and registries.

PGXEditorTools: 1 declared module and 8 enabled plugin dependencies in its descriptor. This is not an execution order.

```mermaid
flowchart LR
  accTitle: Architecture of PGXEditorTools
  accDescr: PGXEditorTools: 1 declared module and 8 enabled plugin dependencies in its descriptor. This is not an execution order.
  P["PGXEditorTools"]
  M0["PGXEditorToolsEditor"]
  P -->|Editor| M0
  D0["PGXCore"]
  P -. requires .-> D0
  D1["PGXVersionControl"]
  P -. requires .-> D1
  D2["PGXGameFlow"]
  P -. requires .-> D2
  D3["PGXSave"]
  P -. requires .-> D3
  D4["PGXPSO"]
  P -. requires .-> D4
  D5["PGXLoading"]
  P -. requires .-> D5
  D6["PGXMGOS"]
  P -. requires .-> D6
  D7["PGXAudio"]
  P -. requires .-> D7
```

[Open full SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxeditortools.svg) · [Mermaid source](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxeditortools.mmd).

Solid lines: declared modules and their Unreal types. Dotted lines: plugin dependencies. Not an execution order.

| Module | Type | Descriptor phase |
|---|---|---|
| `PGXEditorToolsEditor` | Editor | Default |

Plugin dependencies: `PGXCore`, `PGXVersionControl`, `PGXGameFlow`, `PGXSave`, `PGXPSO`, `PGXLoading`, `PGXMGOS`, `PGXAudio`.

**Candidate scope.** Editor-only aggregation layer.

Source guide for **PGX v0.2.0 Development Preview**. Check the release files and validation boundary for your engine patch.
<!-- /pgx-docs:guide-pgxeditortools -->

## Module

- `PGXEditorToolsEditor`

It depends on Core/Registry, VersionControl and the six runtime feature plugins:
Audio, GameFlow, Loading, MGOS, PSO and Save.

## Role

- present a common editor hub;
- host inspectors and dashboards for selected systems;
- expose registry, message and event state for review;
- help authors find configuration and runtime diagnostics;
- provide category/tooling workflows shared by its panels.

Because the module compiles against the aggregated systems, enable it only when
its complete declared dependency set is available. It does not add a runtime
dependency between those feature plugins.
