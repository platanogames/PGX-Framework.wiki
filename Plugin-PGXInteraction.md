# PGXInteraction

Explicit target registry, selection, prompt snapshots and action lifecycle.

<!-- pgx-docs:guide-pgxinteraction -->
## Plugin architecture

[Español](es/Plugin-PGXInteraction) · [All plugins](Public-Plugin-Matrix).

Explicit target registry, selection, prompt snapshots and action lifecycle.

PGXInteraction: 2 declared modules and 1 enabled plugin dependencies in its descriptor. This is not an execution order.

```mermaid
flowchart LR
  accTitle: Architecture of PGXInteraction
  accDescr: PGXInteraction: 2 declared modules and 1 enabled plugin dependencies in its descriptor. This is not an execution order.
  P["PGXInteraction"]
  M0["PGXInteractionRuntime"]
  P -->|Runtime| M0
  M1["PGXInteractionEditor"]
  P -->|Editor| M1
  D0["PGXCore"]
  P -. requires .-> D0
```

[Open full SVG](diagrams/en/pgxinteraction.svg) · [Mermaid source](diagrams/en/pgxinteraction.mmd).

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

Candidate documentation does not replace the published v0.1.1 download.
<!-- /pgx-docs:guide-pgxinteraction -->
