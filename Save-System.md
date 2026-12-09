# PGXSave

PGXSave implements persistence over Core saveable contracts.

<!-- pgx-docs:guide-pgxsave -->
## Plugin architecture

[Español](ES-Save-System) · [All plugins](Public-Plugin-Matrix).

Slots, domains, async save/load, serialization, backup, versioning, migrations and storage providers.

PGXSave: 2 declared modules and 1 enabled plugin dependency in its descriptor. This is not an execution order.

```mermaid
flowchart LR
  accTitle: Architecture of PGXSave
  accDescr: PGXSave: 2 declared modules and 1 enabled plugin dependency in its descriptor. This is not an execution order.
  P["PGXSave"]
  M0["PGXSaveRuntime"]
  P -->|Runtime| M0
  M1["PGXSaveNodes"]
  P -->|UncookedOnly| M1
  D0["PGXCore"]
  P -. requires .-> D0
```

[Open full SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxsave.svg) · [Mermaid source](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxsave.mmd).

Solid lines: declared modules and their Unreal types. Dotted lines: plugin dependencies. Not an execution order.

| Module | Type | Descriptor phase |
|---|---|---|
| `PGXSaveRuntime` | Runtime | Default |
| `PGXSaveNodes` | UncookedOnly | Default |

Plugin dependencies: `PGXCore`.

**Candidate scope.** Project-specific data compatibility remains the integrator's responsibility.

### Entry points

- `UPGXSaveSubsystem` — `Plugins/PGXSave/Source/PGXSaveRuntime/Public/PGXSaveSubsystem.h`
- `UPGXSaveBlueprintLibrary` — `Plugins/PGXSave/Source/PGXSaveRuntime/Public/PGXSaveBlueprintLibrary.h`
- `UPGXSaveTestUtility` — `Plugins/PGXSave/Source/PGXSaveRuntime/Public/PGXSaveTestUtility.h`

### PGX Save: changing a value is not saving a game

The demo updates a value in memory. An explicit context and slot operation asks PGXSave to persist it through a provider. On reopening, the counter is read only after loading a usable save and domain.

```mermaid
sequenceDiagram
  accTitle: PGX Save: changing a value is not saving a game
  accDescr: The demo updates a value in memory. An explicit context and slot operation asks PGXSave to persist it through a provider. On reopening, the counter is read only after loading a usable save and domain.
  participant J as Demo
  participant D as In-memory domain
  participant S as PGXSave
  participant P as Provider
  J->>D: WriteInt · provisional value
  J->>S: SaveContext · context and slot
  S->>P: SaveBytes
  S-->>J: Save result
  Note over J,P: On reopening with an existing slot
  J->>S: LoadContext
  S->>P: LoadBytes
  alt Save and domain loaded
    J->>D: ReadInt · recover counter
  else Cannot recover the data
    Note over J,S: The demo stops without overwriting the save
  end
```

[Open full SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/save-memoria-persistencia.svg) · [Mermaid source](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/save-memoria-persistencia.mmd).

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
<!-- /pgx-docs:guide-pgxsave -->

## Modules

- `PGXSaveRuntime`
- `PGXSaveNodes` (`UncookedOnly`)

## Responsibilities

- save slots and domains;
- synchronous and asynchronous save/load operations;
- serialization and storage providers;
- backup rotation, restore helpers and transaction logging;
- versioning and migration registration;
- Blueprint libraries, async actions and a save-domain K2 node.

Core supplies the shared saveable interface and bridge types. PGXSave owns the
operation, provider and migration lifecycle.
