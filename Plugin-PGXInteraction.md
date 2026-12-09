# PGXInteraction

Explicit target registry, selection, prompt snapshots and action lifecycle.

<!-- pgx-docs:guide-pgxinteraction -->
## Plugin architecture

[Español](ES-Plugin-PGXInteraction) · [All plugins](Public-Plugin-Matrix).

Explicit target registry, selection, prompt snapshots and action lifecycle.

PGXInteraction: 2 declared modules and 1 enabled plugin dependency in its descriptor. This is not an execution order.

```mermaid
flowchart LR
  accTitle: Architecture of PGXInteraction
  accDescr: PGXInteraction: 2 declared modules and 1 enabled plugin dependency in its descriptor. This is not an execution order.
  P["PGXInteraction"]
  M0["PGXInteractionRuntime"]
  P -->|Runtime| M0
  M1["PGXInteractionEditor"]
  P -->|Editor| M1
  D0["PGXCore"]
  P -. requires .-> D0
```

[Open full SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxinteraction.svg) · [Mermaid source](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxinteraction.mmd).

Solid lines: declared modules and their Unreal types. Dotted lines: plugin dependencies. Not an execution order.

| Module | Type | Descriptor phase |
|---|---|---|
| `PGXInteractionRuntime` | Runtime | Default |
| `PGXInteractionEditor` | Editor | Default |

Plugin dependencies: `PGXCore`.

**Candidate scope.** No automatic trace or overlap detector.

### Entry points

- `UPGXInteractionComponent` — `Plugins/PGXInteraction/Source/PGXInteractionRuntime/Public/PGXInteractionComponent.h`
- `UPGXInteractionBlueprintLibrary` — `Plugins/PGXInteraction/Source/PGXInteractionRuntime/Public/PGXInteractionBlueprintLibrary.h`

Source guide for **PGX v0.2.0 Development Preview**. Check the release files and validation boundary for your engine patch.
<!-- /pgx-docs:guide-pgxinteraction -->
