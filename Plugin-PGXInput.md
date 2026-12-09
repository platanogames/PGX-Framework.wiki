# PGXInput

Enhanced Input context application, priority/exclusivity, buffering and manual device override.

<!-- pgx-docs:guide-pgxinput -->
## Plugin architecture

[Español](ES-Plugin-PGXInput) · [All plugins](Public-Plugin-Matrix).

Enhanced Input context application, priority/exclusivity, buffering and manual device override.

PGXInput: 2 declared modules and 2 enabled plugin dependencies in its descriptor. This is not an execution order.

```mermaid
flowchart LR
  accTitle: Architecture of PGXInput
  accDescr: PGXInput: 2 declared modules and 2 enabled plugin dependencies in its descriptor. This is not an execution order.
  P["PGXInput"]
  M0["PGXInputRuntime"]
  P -->|Runtime| M0
  M1["PGXInputEditor"]
  P -->|Editor| M1
  D0["PGXCore"]
  P -. requires .-> D0
  D1["EnhancedInput"]
  P -. requires .-> D1
```

[Open full SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxinput.svg) · [Mermaid source](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxinput.mmd).

Solid lines: declared modules and their Unreal types. Dotted lines: plugin dependencies. Not an execution order.

| Module | Type | Descriptor phase |
|---|---|---|
| `PGXInputRuntime` | Runtime | Default |
| `PGXInputEditor` | Editor | Default |

Plugin dependencies: `PGXCore`, `EnhancedInput`.

**Candidate scope.** No rebinding or automatic device detection.

### Entry points

- `UPGXInputDeviceManager` — `Plugins/PGXInput/Source/PGXInputRuntime/Public/PGXInputDeviceManager.h`
- `UPGXInputSubsystem` — `Plugins/PGXInput/Source/PGXInputRuntime/Public/PGXInputSubsystem.h`
- `UPGXInputBlueprintLibrary` — `Plugins/PGXInput/Source/PGXInputRuntime/Public/PGXInputBlueprintLibrary.h`

Source guide for **PGX v0.2.0 Development Preview**. Check the release files and validation boundary for your engine patch.
<!-- /pgx-docs:guide-pgxinput -->
