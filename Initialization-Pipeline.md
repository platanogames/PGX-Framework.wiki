# Initialization Pipeline

PGX follows Unreal lifecycle boundaries rather than creating a separate process
bootstrap.

```mermaid
flowchart LR
  Module[Module load] --> Settings[Settings and asset discovery]
  Settings --> Subsystem[Subsystem initialization]
  Subsystem --> Register[Registries, listeners and observables]
  Register --> Ready[Domain ready state]
  Ready --> Shutdown[Unregister and deinitialize]
```

Modules register tabs, factories and other module-level hooks at startup. Subsystems resolve their
configuration when their Unreal scope is available, bind messages/delegates and
publish observable readiness. Deinitialization removes listeners and owned
registrations.

Optional sibling coordination must tolerate the receiver being absent and should
use Core contracts instead of relying on undocumented load order.
