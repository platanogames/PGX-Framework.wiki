# PGXGameFlow

PGXGameFlow provides a multichannel state machine whose states are identified by
Gameplay Tags.

<!-- pgx-docs:guide-pgxgameflow -->
## Plugin architecture

[Español](ES-GameFlow-System) · [All plugins](Public-Plugin-Matrix).

Multi-channel Gameplay Tag state machine, rules, history and session state.

PGXGameFlow: 2 declared modules and 1 enabled plugin dependency in its descriptor. This is not an execution order.

```mermaid
flowchart LR
  accTitle: Architecture of PGXGameFlow
  accDescr: PGXGameFlow: 2 declared modules and 1 enabled plugin dependency in its descriptor. This is not an execution order.
  P["PGXGameFlow"]
  M0["PGXGameFlowRuntime"]
  P -->|Runtime| M0
  M1["PGXGameFlowEditor"]
  P -->|Editor| M1
  D0["PGXCore"]
  P -. requires .-> D0
```

[Open full SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxgameflow.svg) · [Mermaid source](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxgameflow.mmd).

Solid lines: declared modules and their Unreal types. Dotted lines: plugin dependencies. Not an execution order.

| Module | Type | Descriptor phase |
|---|---|---|
| `PGXGameFlowRuntime` | Runtime | Default |
| `PGXGameFlowEditor` | Editor | Default |

Plugin dependencies: `PGXCore`.

**Candidate scope.** APIs may change during the preview.

If there is no rule for the exact source state, **the rule check passes**. A configured allowlist or a matching veto can restrict the destination; channel, redundancy and queue checks still apply.

### Entry points

- `UPGXGameFlowSubsystem` — `Plugins/PGXGameFlow/Source/PGXGameFlowRuntime/Public/PGXGameFlowSubsystem.h`
- `UPGXLevelTransitionSubsystem` — `Plugins/PGXGameFlow/Source/PGXGameFlowRuntime/Public/PGXLevelTransitionSubsystem.h`
- `UPGXSessionManager` — `Plugins/PGXGameFlow/Source/PGXGameFlowRuntime/Public/PGXSessionManager.h`

### GameFlow: do the rules allow this destination?

The rule is looked up for the source state. With no rule, this check passes. A configured allowlist or a matching veto can reject the transition. Passing does not guarantee application.

```mermaid
flowchart TD
  accTitle: GameFlow: do the rules allow this destination?
  accDescr: The rule is looked up for the source state. With no rule, this check passes. A configured allowlist or a matching veto can reject the transition. Passing does not guarantee application.
  A["Source state and destination"] --> B{"Rule for that source state?"}
  B -->|No| OK["Pass the rule check"]
  B -->|Yes| C{"Is the allowlist empty or does an allowed branch match?"}
  C -->|No| NO["Reject the transition"]
  C -->|Yes| D{"Does any veto match the destination?"}
  D -->|Yes| NO
  D -->|No| OK
```

[Open full SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/gameflow-reglas.svg) · [Mermaid source](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/gameflow-reglas.mmd).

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
<!-- /pgx-docs:guide-pgxgameflow -->

## Modules

- `PGXGameFlowRuntime`
- `PGXGameFlowEditor`

## Responsibilities

- state channels and transitions;
- authored rules and configuration;
- history and session state;
- native/Blueprint operations and delegates;
- typed Core bridge messages for optional system coordination.

PGXGameFlow does not directly depend on PGXLoading or PGXPSO at runtime. State
changes and temporary set/revert requests cross the Core message boundary.
