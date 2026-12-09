# PGXTutorials

Editor tutorial hub, overlays and guided actions.

<!-- pgx-docs:guide-pgxtutorials -->
## Plugin architecture

[Español](ES-Plugin-PGXTutorials) · [All plugins](Public-Plugin-Matrix).

Editor tutorial hub, overlays and guided actions.

PGXTutorials: 1 declared module and 2 enabled plugin dependencies in its descriptor. This is not an execution order.

```mermaid
flowchart LR
  accTitle: Architecture of PGXTutorials
  accDescr: PGXTutorials: 1 declared module and 2 enabled plugin dependencies in its descriptor. This is not an execution order.
  P["PGXTutorials"]
  M0["PGXTutorialsEditor"]
  P -->|Editor| M0
  D0["PGXCore"]
  P -. requires .-> D0
  D1["EditorScriptingUtilities"]
  P -. requires .-> D1
```

[Open full SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxtutorials.svg) · [Mermaid source](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxtutorials.mmd).

Solid lines: declared modules and their Unreal types. Dotted lines: plugin dependencies. Not an execution order.

| Module | Type | Descriptor phase |
|---|---|---|
| `PGXTutorialsEditor` | Editor | Default |

Plugin dependencies: `PGXCore`, `EditorScriptingUtilities`.

**Candidate scope.** No stable public extension headers claimed in this preview.

Source guide for **PGX v0.2.0 Development Preview**. Check the release files and validation boundary for your engine patch.
<!-- /pgx-docs:guide-pgxtutorials -->
