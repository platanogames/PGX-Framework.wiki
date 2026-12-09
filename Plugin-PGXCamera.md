# PGXCamera

Camera mode and configuration state.

<!-- pgx-docs:guide-pgxcamera -->
## Plugin architecture

[Español](ES-Plugin-PGXCamera) · [All plugins](Public-Plugin-Matrix).

Camera mode and configuration state.

PGXCamera: 2 declared modules and 1 enabled plugin dependency in its descriptor. This is not an execution order.

```mermaid
flowchart LR
  accTitle: Architecture of PGXCamera
  accDescr: PGXCamera: 2 declared modules and 1 enabled plugin dependency in its descriptor. This is not an execution order.
  P["PGXCamera"]
  M0["PGXCameraRuntime"]
  P -->|Runtime| M0
  M1["PGXCameraEditor"]
  P -->|Editor| M1
  D0["PGXCore"]
  P -. requires .-> D0
```

[Open full SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxcamera.svg) · [Mermaid source](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxcamera.mmd).

Solid lines: declared modules and their Unreal types. Dotted lines: plugin dependencies. Not an execution order.

| Module | Type | Descriptor phase |
|---|---|---|
| `PGXCameraRuntime` | Runtime | Default |
| `PGXCameraEditor` | Editor | PostEngineInit |

Plugin dependencies: `PGXCore`.

**Candidate scope.** No blending, modifiers or collision resolution.

### Entry points

- `UPGXCameraSubsystem` — `Plugins/PGXCamera/Source/PGXCameraRuntime/Public/PGXCameraSubsystem.h`
- `UPGXCameraComponent` — `Plugins/PGXCamera/Source/PGXCameraRuntime/Public/PGXCameraComponent.h`

Source guide for **PGX v0.2.0 Development Preview**. Check the release files and validation boundary for your engine patch.
<!-- /pgx-docs:guide-pgxcamera -->
