# PGXCore Foundation

PGXCore is the dependency root for this release. It contains five
modules with distinct target roles:

- `PGXCoreRuntime`: shared runtime contracts and subsystems;
- `PGXCoreEditor`: editor primitives and inspection support;
- `PGXCoreNodes`: UncookedOnly Blueprint graph support;
- `PGXCoreDeveloper`: developer diagnostics/support;
- `PGXRegistryEditor`: tagged registry authoring and inspection.

<!-- pgx-docs:guide-pgxcore -->
## Plugin architecture

[Español](ES-Core-Foundation) · [All plugins](Public-Plugin-Matrix).

Shared types, subsystems, configuration, registry, messages, event handlers, logging, trace, observability, validation and editor primitives.

PGXCore: 5 declared modules and 1 enabled plugin dependency in its descriptor. This is not an execution order.

```mermaid
flowchart LR
  accTitle: Architecture of PGXCore
  accDescr: PGXCore: 5 declared modules and 1 enabled plugin dependency in its descriptor. This is not an execution order.
  P["PGXCore"]
  M0["PGXCoreRuntime"]
  P -->|Runtime| M0
  M1["PGXCoreEditor"]
  P -->|Editor| M1
  M2["PGXCoreNodes"]
  P -->|UncookedOnly| M2
  M3["PGXCoreDeveloper"]
  P -->|DeveloperTool| M3
  M4["PGXRegistryEditor"]
  P -->|Editor| M4
  D0["SlateIM"]
  P -. requires .-> D0
```

[Open full SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxcore.svg) · [Mermaid source](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxcore.mmd).

Solid lines: declared modules and their Unreal types. Dotted lines: plugin dependencies. Not an execution order.

| Module | Type | Descriptor phase |
|---|---|---|
| `PGXCoreRuntime` | Runtime | Default |
| `PGXCoreEditor` | Editor | Default |
| `PGXCoreNodes` | UncookedOnly | Default |
| `PGXCoreDeveloper` | DeveloperTool | Default |
| `PGXRegistryEditor` | Editor | Default |

Plugin dependencies: `SlateIM`.

**Candidate scope.** Foundation for the selected plugin graph.

### Entry points

- `UPGXAPIManager` — `Plugins/PGXCore/Source/PGXCoreRuntime/Public/Subsystems/PGXAPIManager.h`
- `UPGXConfigSubsystem` — `Plugins/PGXCore/Source/PGXCoreRuntime/Public/Subsystems/PGXConfigSubsystem.h`
- `UPGXCoreTaggedRegistrySubsystem` — `Plugins/PGXCore/Source/PGXCoreRuntime/Public/Subsystems/PGXCoreTaggedRegistrySubsystem.h`

### Demo: when does an interaction count?

The demo chooses the next number, GameFlow validates the state and Save persists the data. The counter is confirmed only when saving succeeds. On failure it restores the prior value and requests the previous state when applicable.

```mermaid
flowchart TD
  accTitle: Demo: when does an interaction count?
  accDescr: The demo chooses the next number, GameFlow validates the state and Save persists the data. The counter is confirmed only when saving succeeds. On failure it restores the prior value and requests the previous state when applicable.
  A["The demo receives an interaction"] --> B["Calculate the next counter value"]
  B --> C{"Does GameFlow accept the state change?"}
  C -->|No| F["Stop without writing the new value"]
  C -->|Yes| D["Write the provisional value to the domain"]
  D --> E{"Does SaveContext succeed?"}
  E -->|Yes| G["Confirm the new counter"]
  E -->|No| H["Restore the previous in-memory value"]
  H --> I["Request the previous state if applicable"]
```

[Open full SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/demo-contador.svg) · [Mermaid source](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/demo-contador.mmd).

Source guide for **PGX v0.2.0 Development Preview**. Check the release files and validation boundary for your engine patch.
<!-- /pgx-docs:guide-pgxcore -->

## Capability groups

- configuration, profiles and platform-aware budgets;
- tagged data registry and discovery;
- typed messages and bridge payloads;
- Gameplay Tag-to-handler resolution;
- construction and shared base classes;
- logging, trace, observability and validation;
- Blueprint libraries and editor extension points.

Core deliberately avoids plugin dependencies on feature systems. Domain-specific
factories and discovery use late-bound contracts, so the dependency direction
stays inward.
