# Initialization Pipeline -- Deterministic Boot Sequence

## The Problem

In a typical Unreal Engine 5 project with ten or more interconnected subsystems,
startup order is effectively undefined. The engine creates `UGameInstanceSubsystem`
objects in an order determined by module load sequence, which itself varies between
editor, standalone, and cooked builds. When System A queries System B during its own
`Initialize()`, but B has not initialized yet, you get one of three outcomes:

1. **Hard crash** -- null pointer dereference on a subsystem that does not exist yet.
2. **Silent wrong state** -- the query returns default/empty data, and the calling
   system proceeds with incorrect assumptions that only manifest minutes later.
3. **Race condition** -- it works in the editor, fails in shipping, because the
   module load order changed between configurations.

None of these are acceptable. A framework that ships to production needs a
deterministic, repeatable, documented boot sequence.

---

## The PGX Solution

PGX enforces a fixed initialization chain across all of its subsystems:

```
Profile --> GameFlow --> Log --> Save --> PSO --> Widget --> Audio --> Registry --> Message --> EventHandler
   [1]        [2]       [3]     [4]     [5]      [6]      [7]       [8]         [9]         [10]
```

Each subsystem declares its predecessor as an explicit initialization dependency
using the engine's built-in `InitializeDependency<T>()` mechanism. This means:

- The engine itself guarantees the order. No custom init manager needed.
- If a dependency is missing (plugin disabled), the engine reports it at startup.
- The chain is visible in code and enforced at compile time.

---

## Why This Specific Order

The ordering is not arbitrary. Each link in the chain has a concrete technical
justification.

### 1. Profile (First)

Profile is the "constitutional court" of the framework. It resolves platform
capabilities, resource budgets, and feature policies from a layered configuration
model. Every other system queries Profile during its own initialization to determine
its operating constraints.

Example: Audio asks Profile whether the current platform supports HRTF. If Profile
has not resolved yet, Audio cannot configure its spatial backend.

### 2. GameFlow (After Profile)

GameFlow provides the application-wide state context using GameplayTag channels.
Systems like Loading, PSO, and Audio register for state-change notifications during
their own init. GameFlow must be ready to accept those registrations.

### 3. Log (After GameFlow)

The polymorphic logging system reads verbosity limits and output routing policies
from the resolved Profile. It also observes GameFlow state to adjust log severity
during critical transitions (e.g., suppressing verbose output during level loads).

### 4. Save (After Log)

The persistence system needs Profile to know its storage policies (save mode,
encryption flags, compression). It needs Log to be operational for reporting slot
discovery results. It does not depend on GameFlow directly, but the chain ordering
means GameFlow is guaranteed ready.

### 5. PSO (After Save)

Pipeline State Object warm-up reads its shader precache manifests from configuration
assets. It also queries GameFlow state to decide whether to begin compilation
immediately or defer. PSO progress is later consumed by the Loading system.

### 6. Widget (After PSO)

The UI overlay layer needs PSO progress data available for display. It also queries
Profile to determine resolution scaling and widget budget limits.

### 7. Audio (After Widget)

Audio initializes two subsystems (session-persistent and per-level). It reads
platform traits from Profile, registers for GameFlow state changes, and sets up
save integration for user volume preferences. All of those systems must be ready.

### 8. Registry (After Audio)

The central data registry performs an AssetRegistry scan to index all framework
Data Assets. By this point, all systems that register their own assets (Save slots,
Audio definitions, PSO configs) have already done so.

### 9. Message (After Registry)

The pub/sub message bus. It initializes late because early-init systems communicate
through direct delegate bindings. Message is the infrastructure for runtime
cross-plugin communication, not for bootstrap.

### 10. EventHandler (After Message)

The data-driven behavior resolution bus depends on Message because its built-in
handlers communicate with other systems exclusively through message broadcasts.
EventHandler is the last link because it is the most "runtime" of the
infrastructure systems.

---

## Three Subsystem Scopes

PGX uses three of UE5's subsystem lifetime scopes, chosen deliberately for each
system's persistence requirements.

```
+----------------------------------------------------------+
|  UGameInstanceSubsystem                                  |
|  Lifetime: entire game session (editor PIE = one session)|
|                                                          |
|  Profile, GameFlow, Log, Save, PSO, LevelFlow, Loading, |
|  Audio (session), Message, EventHandler, Data Registry   |
|                                                          |
|  +----------------------------------------------------+  |
|  |  UWorldSubsystem                                   |  |
|  |  Lifetime: one UWorld (destroyed on level change)  |  |
|  |                                                    |  |
|  |  Audio (per-level mix), Construction               |  |
|  +----------------------------------------------------+  |
|                                                          |
+----------------------------------------------------------+

+----------------------------------------------------------+
|  UEngineSubsystem                                        |
|  Lifetime: entire editor session (survives PIE start/    |
|  stop, level changes, even map reloads)                  |
|                                                          |
|  Memory/GC Observability (MGOS)                          |
+----------------------------------------------------------+
```

**GameInstance** is the workhorse. Most PGX systems live here because they manage
data that persists across level transitions -- save slots, audio settings, flow
state, loading screen overlays.

**World** is used for systems that are inherently per-level. The audio mix subsystem
manages spatial sound, ambient zones, and ducking rules that are specific to the
current map. Construction manages actor composition that only makes sense within a
loaded world.

**Engine** is reserved for observability. The memory and GC monitoring system must
survive PIE sessions to track allocation trends across play-test iterations. It uses
the engine-scope ticker (not the world timer manager, which does not exist at this
scope).

---

## Config Asset Auto-Discovery

Every PGX subsystem follows the same data-driven initialization pattern:

```
Initialize()
  |
  +-- InitializeDependency<PreviousSubsystem>()
  |
  +-- AssetRegistry scan for Config Data Asset
  |     |
  |     +-- Found? --> Read configuration values
  |     +-- Not found? --> Use compiled defaults, log warning
  |
  +-- Apply configuration
  |
  +-- Register console commands
  |
  +-- Fire "system ready" delegate
```

The Config Data Asset is a specialized asset type that the developer creates in the
Content Browser. Each system has exactly one config type. The subsystem discovers it
at initialization through an AssetRegistry query filtered by asset class -- no manual
registration, no path hardcoding.

This timing is safe because UE5 guarantees that the AssetRegistry is fully
populated by the time `UGameInstanceSubsystem::Initialize()` runs, in both editor
and packaged builds.

If no config asset exists, the system operates with sensible defaults. The developer
is never forced to create configuration before getting a working system.

---

## Delegate Lifecycle: The Symmetric Pair Rule

Delegate binding is the number-one source of crashes in Unreal Engine projects. The
pattern is always the same: System A binds a delegate to System B during init, then
System B is destroyed before System A unbinds. The next time B's delegate fires
(or is cleaned up), it dereferences a stale pointer.

PGX enforces a simple invariant: **every bind has a symmetric unbind**.

```
GameInstance Subsystem:
  Initialize()    --> Bind delegates
  Deinitialize()  --> Unbind delegates    <-- symmetric pair

World Subsystem:
  Initialize()    --> Bind delegates
  Deinitialize()  --> Unbind delegates    <-- symmetric pair

Actor / Component:
  BeginPlay()     --> Bind delegates
  EndPlay()       --> Unbind delegates    <-- symmetric pair

Slate Widget:
  Construct()     --> Bind delegates
  ~Destructor()   --> Unbind delegates    <-- symmetric pair
```

There are no exceptions. Every delegate addition in the codebase has a corresponding
removal in the teardown function of the same scope. This is enforced through code
review and automated auditing.

---

## What Happens When a Plugin Is Disabled

The star topology means any L2 plugin can be removed without breaking others. The
initialization chain handles this naturally:

```
Full chain:    Profile -> GameFlow -> Log -> Save -> PSO -> ...
Remove PSO:    Profile -> GameFlow -> Log -> Save -> [skip] -> Widget -> ...
```

Because `InitializeDependency` only affects ordering (not hard linking), removing a
plugin from the project simply removes it from the chain. Systems that followed the
removed system still initialize -- they just no longer wait for it. Systems that
queried the removed system via the message bus receive no responses, which they
handle as expected null/empty states.

---

## The Three Documented Topology Exceptions

The star architecture rule says L2 plugins depend only on L1 Core. Three systems
break this rule with explicit, documented justification:

```
                        +-------------+
                        |  L1 Core    |
                        +------+------+
                               |
          +--------------------+--------------------+
          |                    |                    |
     +---------+         +---------+         +----------+
     |  Save   |         |  Audio  |         | GameFlow |
     +---------+         +---------+         +-----+----+
                                                   |
                                          +--------+--------+
                                          |                 |
                                    +---------+       +---------+
                                    | Loading |       |   PSO   |
                                    +---------+       +---------+
                                          |
                                    +---------+
                                    |   PSO   |  (also depends)
                                    +---------+
```

- **Loading depends on GameFlow**: The loading screen must set the application to a
  "loading" flow state during transitions. It cannot do this through the message bus
  because the state change must be synchronous and immediate.
- **Loading depends on PSO**: The loading screen coordinates with shader precaching
  to show combined progress. "Level 80% loaded + Shaders 60% compiled = 70% total."
- **PSO depends on GameFlow**: PSO activates or pauses pipeline compilation based on
  the current game state (e.g., pause during menus, resume on gameplay).

These three are the only permitted cross-L2 runtime dependencies. Any new exception
requires explicit architectural justification.

---

## Console Verification

Every system registers console commands during initialization. This means the set of
available commands is itself a diagnostic tool:

```
> pgx.profile.status      // Profile budget summary
> pgx.gameflow.state      // Current tag per channel
> pgx.log.status          // Active sinks and verbosity
> pgx.save.status         // Slots, contexts, active save
> pgx.pso.status          // Compilation state and progress
> pgx.audio.status        // Backend, channels, pool usage
> pgx.registry.list       // All databases with entry counts
> pgx.message.status      // Channels, listeners, history size
> pgx.event.status        // Registered handlers, cache usage
```

If a console command is missing, the system did not initialize. The absence is the
diagnostic.

---

## Key Takeaways

1. **Order is explicit, not emergent.** The ten-system chain is declared in code and
   enforced by the engine. It does not depend on module load order or platform.

2. **Each scope has a reason.** GameInstance for session data, World for level data,
   Engine for observability. No system is in the wrong scope.

3. **Config discovery is safe.** AssetRegistry is guaranteed ready at
   GameInstanceSubsystem init time. No timing hacks needed.

4. **Delegates are symmetric.** Every bind has an unbind. The lifecycle scope
   determines where each pair lives.

5. **Plugins are removable.** The star topology means any L2 plugin can be disabled
   without cascading failures. Three documented exceptions exist for systems that
   require synchronous coordination.

---

## Resumen en Espanol

PGX resuelve el problema de orden de inicializacion indefinido en UE5 con una cadena determinista de 10 subsistemas: Profile, GameFlow, Log, Save, PSO, Widget, Audio, Registry, Message, EventHandler. Cada subsistema declara su dependencia usando el mecanismo nativo del engine, sin necesidad de un manager custom. Profile se inicializa primero porque todos los demas consultan sus politicas de plataforma y presupuestos. El framework usa tres scopes de subsistema segun la duracion de los datos: GameInstance para datos de sesion, World para datos por nivel, y Engine para observabilidad de memoria que sobrevive reinicios de PIE. Cada sistema descubre su Config Data Asset automaticamente via AssetRegistry durante Initialize(), sin paths hardcodeados. La regla de pares simetricos para delegates (bind en init, unbind en deinit) elimina la causa numero uno de crashes en proyectos UE5. Tres excepciones documentadas rompen la topologia estrella por necesidad tecnica justificada: Loading depende de GameFlow y PSO, PSO depende de GameFlow.
