# PGXAbility

Experimental Gameplay Ability System facades for abilities, attributes and effects.

<!-- pgx-docs:guide-pgxability -->
## Plugin architecture

[Español](ES-Plugin-PGXAbility) · [All plugins](Public-Plugin-Matrix).

Experimental Gameplay Ability System facades for abilities, attributes and effects.

PGXAbility: 2 declared modules and 2 enabled plugin dependencies in its descriptor. This is not an execution order.

```mermaid
flowchart LR
  accTitle: Architecture of PGXAbility
  accDescr: PGXAbility: 2 declared modules and 2 enabled plugin dependencies in its descriptor. This is not an execution order.
  P["PGXAbility"]
  M0["PGXAbilityRuntime"]
  P -->|Runtime| M0
  M1["PGXAbilityEditor"]
  P -->|Editor| M1
  D0["PGXCore"]
  P -. requires .-> D0
  D1["GameplayAbilities"]
  P -. requires .-> D1
```

[Open full SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxability.svg) · [Mermaid source](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxability.mmd).

Solid lines: declared modules and their Unreal types. Dotted lines: plugin dependencies. Not an execution order.

| Module | Type | Descriptor phase |
|---|---|---|
| `PGXAbilityRuntime` | Runtime | Default |
| `PGXAbilityEditor` | Editor | Default |

Plugin dependencies: `PGXCore`, `GameplayAbilities`.

**Candidate scope.** Projects own ActorInfo and replication setup.

### Entry points

- `UPGXAbilitySubsystem` — `Plugins/PGXAbility/Source/PGXAbilityRuntime/Public/PGXAbilitySubsystem.h`
- `UPGXAbilityComponent` — `Plugins/PGXAbility/Source/PGXAbilityRuntime/Public/PGXAbilityComponent.h`
- `UPGXAbilityBlueprintLibrary` — `Plugins/PGXAbility/Source/PGXAbilityRuntime/Public/PGXAbilityBlueprintLibrary.h`

Candidate documentation does not replace the published v0.1.1 download.
<!-- /pgx-docs:guide-pgxability -->
