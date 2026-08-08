# PGXGameFlow

PGXGameFlow provides a multi-channel state machine whose states are identified by
Gameplay Tags.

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
