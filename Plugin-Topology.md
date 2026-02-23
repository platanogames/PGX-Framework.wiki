# Plugin Topology -- Star Architecture for Modular UE5 Frameworks

> PGX v0.4.0 | 26 Plugins | Star Topology | 3 Validated Exceptions

---

## The Problem

In most Unreal Engine projects, plugins develop organic dependencies over time. The save system needs to check the game state, so it adds a dependency on the game flow plugin. The loading system needs to play a sound, so it adds a dependency on the audio plugin. The audio plugin needs to know when loading completes, so it adds a dependency back on the loading plugin.

Within a year, the dependency graph looks like this:

```
    Save ----> GameFlow ----> Audio
      |            ^            |
      |            |            |
      +---> Loading <-----------+
               |
               +----> PSO ----> GameFlow
```

Now try removing the Audio plugin. Loading breaks because it references Audio. Save might break because Loading broke. GameFlow might break because the build order changed. The project has become a monolith disguised as plugins.

This is not hypothetical. This is how every large UE project evolves without structural enforcement.

---

## The Solution: Star Topology

PGX enforces a different shape. Every feature plugin (L2) depends on exactly one thing: the Core Runtime (L1). No feature plugin depends on any other feature plugin. The dependency graph is a star, not a web.

```
                              +------------------+
                              |                  |
                              |   L1: Core       |
                              |   Runtime        |
                              |                  |
                              |  Message Bus     |
                              |  Event Handler   |
                              |  Data Registry   |
                              |  Construction    |
                              |  Profile         |
                              |  Log             |
                              |  Config          |
                              |                  |
                              +--------+---------+
                                       |
            +----------+------+--------+--------+------+----------+
            |          |      |        |        |      |          |
            v          v      v        v        v      v          v
        +------+  +-------+ +----+ +------+ +------+ +----+ +--------+
        | Save |  |GameFl.| |PSO | |Audio | |Load. | |MGOS| |LevelFl.|
        +------+  +-------+ +----+ +------+ +------+ +----+ +--------+

        Each box depends ONLY on L1. No horizontal arrows exist.
```

Every arrow points upward toward L1. No arrow connects two L2 nodes. This is the invariant that makes the entire framework modular.

---

## The Three Layers in Detail

### Layer 1: Core Runtime

The hub of the star. Contains infrastructure systems that any feature plugin might need:

- **Message Bus**: Typed publish-subscribe messaging. Any plugin can broadcast on a tagged channel. Any plugin can subscribe. Publisher and subscriber do not know about each other.
- **Event Handler**: Data-driven behavior resolution. Route events to handlers by Gameplay Tag. Supports priority ordering, lifecycle policies (singleton, cached, ephemeral), and telemetry.
- **Data Registry**: Runtime asset discovery and lookup by tag.
- **Construction System**: Data-driven actor composition through Data Assets.
- **Profile**: Platform capabilities, budgets, and feature detection.
- **Log**: Polymorphic structured logging with domain-specific rendering.
- **Configuration**: System-wide settings management.

L1 depends only on Unreal Engine core modules. It has no external dependencies.

### Layer 2: Feature Plugins

The spokes of the star. Each plugin solves one specific problem:

| Plugin | Scope |
|--------|-------|
| **Save** | Persistence: slots, auto-save, versioning, compression, async I/O, migration |
| **GameFlow** | State machine: multi-channel phases, tag-driven transitions, validation |
| **PSO** | Shader warm-up: batched pipeline compilation, concurrency control |
| **Audio** | Sound management: dual backends, 5-layer mix, ducking, HDR, music, dialogue |
| **Loading** | Level transitions: deterministic timing, async loading, loading screens |
| **LevelFlow** | Level orchestration: sub-level management, transition coordination |
| **MGOS** | GC observability: inference-based monitoring, leak detection, profiling |

Each of these plugins declares a single build dependency on L1. That is the structural guarantee.

Fourteen additional L2 slots are scaffolded (Input, Camera, UI, Ability, Inventory, Interaction, Spawn, AI, Animation, Materials, VFX, Cinematic, Multiplayer, Online) with plugin structure ready for implementation.

### Tool Plugins

Editor-only plugins that do not run in shipping builds:

| Plugin | Purpose |
|--------|---------|
| **Editor Tools** | System observer, test dashboard, visual showcase |
| **Docs** | In-editor Markdown documentation viewer |
| **Sim Harness** | Deep injection testing across 13 systems |
| **Scaffold** | Automated project scaffolding with templates |
| **Version Control** | Git integration for editor workflow |
| **Agent Bridge** | HTTP automation bridge for external tools |

Tool plugins may reference L2 Runtime modules in their editor code (for inspector panels and factories), but this is editor-only -- no runtime coupling.

---

## The Three Validated Exceptions

Architectural purity has a cost. There are three places where the star topology bends because deterministic ordering cannot be achieved through the message bus.

### Exception 1: Loading depends on GameFlow

**Why**: The loading system manages level transitions. Before initiating a transition, it must verify the current game flow state. A transition during an invalid state (for example, during a cinematic that must not be interrupted) causes race conditions. The loading system queries game flow state synchronously at the moment of transition.

**Why not the message bus**: The message bus is asynchronous. Loading needs a synchronous, guaranteed answer: "Is it safe to transition right now?" A message with an eventual response introduces timing uncertainty that could cause the transition to begin before the answer arrives.

### Exception 2: Loading depends on PSO

**Why**: When a level loads, Pipeline State Objects (shaders) must be compiled before the player sees the level. The loading system coordinates this by checking PSO warm-up status. If the level is displayed before PSO completes, the player experiences visible hitches as shaders compile on demand.

**Why not the message bus**: Same reason. Loading needs to gate level display on PSO completion. An asynchronous message could arrive after the level is already visible.

### Exception 3: PSO depends on GameFlow

**Why**: Different game states require different shader pipelines. Menu shaders differ from gameplay shaders. The PSO system must know when the game state changes to activate the correct pipeline set. If PSO does not track game flow state, it either warms up everything (wasting memory) or warms up the wrong set (causing hitches at state transitions).

**Why not the message bus**: PSO must activate the correct pipeline set before any rendering occurs in the new state. A message bus notification would arrive during the state transition, which may be too late for the first frame.

### The Triangle

These three exceptions form a small, self-contained triangle:

```
            +----------+
            | GameFlow |
            +----+-----+
                 ^  ^
                 |   \
                 |    \
            +----+     +-----+
            |Load.|----->| PSO |
            +-----+     +-----+
```

No other L2 plugins participate in this triangle. No new exceptions have been added since the architecture was designed. The workspace manifest encodes these exceptions, and the CI validation script rejects any build configuration that adds a new L2-to-L2 dependency without updating the exception list.

---

## What Happens When You Remove a Plugin?

This is the real test of modularity. Consider removing the Audio plugin:

1. Delete the Audio plugin folder.
2. Remove it from the workspace manifest.
3. Build.

Nothing else breaks. The Save system still works. GameFlow still works. Loading still works. Any code that communicated with Audio through the message bus simply sends messages that nobody receives -- which is safe by design (the message bus does not error on undelivered messages).

The only code that references Audio directly is:
- Audio's own editor inspector panel (which is gone with the plugin)
- Tool plugins that reference Audio for testing (which gracefully detect the missing subsystem)

This is not theoretical. During development, plugins have been temporarily disabled for debugging. The framework compiles and runs with any subset of L2 plugins present.

### The Distribution Model

Because each L2 plugin depends only on L1, any plugin can be distributed independently:

```
    Minimal distribution:     L1 Core
    Save-only distribution:   L1 Core + Save
    Audio-only distribution:  L1 Core + Audio
    Full distribution:        L1 Core + all L2 + Tools
```

A studio that only needs the Save system gets L1 and Save. They do not pay for Audio, PSO, or Loading in binary size, compile time, or complexity.

---

## Editor Module Cross-References

The star topology rule applies to **runtime** modules. Editor modules (which only exist in the Unreal Editor, not in shipping builds) have a different, more permissive rule.

Editor modules may reference L2 Runtime modules for:
- **Factories**: Creating Data Assets for any system from the Content Browser
- **Inspector panels**: Displaying live data from any subsystem
- **Type actions**: Assigning colors and categories to Data Asset types
- **Observer snapshots**: Collecting status from all subsystems for the system observer

This is safe because editor modules do not ship. They introduce no runtime coupling. A game compiled for distribution contains only runtime modules, and those runtime modules follow the strict star topology.

```
    RUNTIME (shipping build):          EDITOR (development only):

    L1 Core <--- L2 Save              CoreEditor ---> SaveRuntime
    L1 Core <--- L2 Audio             CoreEditor ---> AudioRuntime
    L1 Core <--- L2 PSO               CoreEditor ---> PSORuntime
                                       (for factories, inspectors,
                                        type actions)
```

---

## How the Topology Is Enforced

The star topology is not a guideline. It is enforced at multiple levels:

**Build system**: Each L2 plugin's build configuration lists only L1 as a runtime dependency. The build tool rejects unknown dependencies.

**Workspace manifest**: A machine-readable JSON file declares every plugin, its layer, and its permitted dependencies. The three exceptions are encoded explicitly with justification strings.

**Validation script**: A CI-compatible Python script reads the workspace manifest, scans build configurations, and verifies that the actual dependency graph matches the declared topology. Any deviation fails the validation.

**Code review**: The 15-deliverable checklist includes a build dependency verification step. A system cannot be marked as complete if its build configuration violates the topology.

---

## Scaling the Star

### Adding a New L2 Plugin

1. Create a new plugin folder with Runtime (and optionally Editor) module.
2. Add the single L1 dependency to the build configuration.
3. Register the plugin in the workspace manifest.
4. Implement the 15 per-system deliverables.

The existing 25 plugins do not change. Build times increase by only the new module's compilation cost, not proportionally to the framework's size. The dependency graph gains one new spoke.

### When the Star Is Not Enough

Some future systems may require new L2-to-L2 exceptions. The framework's position is pragmatic: exceptions are permitted when justified by hard technical requirements (deterministic ordering, synchronous queries, load-order dependencies). They are never permitted for convenience ("it would be easier to call Audio directly from Save").

The bar for a new exception:
1. Demonstrate that the message bus cannot solve the problem due to timing requirements.
2. Document the justification in the workspace manifest.
3. Update the validation script to accept the new exception.
4. Have the exception reviewed as part of the system's completion checklist.

In practice, the three original exceptions have been sufficient for 13 production systems and 14 scaffolded systems. The star topology has held.

---

## Communication Through the Hub

If L2 plugins cannot reference each other, how do they coordinate? Through L1 infrastructure services that act as intermediaries.

### The Message Bus

The Message Bus is a typed publish-subscribe system. Any plugin broadcasts a message on a tagged channel. Any plugin subscribes to that channel. The broadcaster does not know who listens. The listener does not know who broadcasts.

```
    Save System                              Audio System
    +-----------+                            +-----------+
    |           |                            |           |
    | completes |----> Message Bus ----+---->| plays     |
    | auto-save |      (L1)           |     | confirm   |
    |           |                     |     | sound     |
    +-----------+                     |     +-----------+
                                      |
                                      |     Loading System
                                      |     +-----------+
                                      |     |           |
                                      +---->| notes     |
                                            | safe to   |
                                            | transition|
                                            +-----------+
```

Save, Audio, and Loading never reference each other. They reference the Message Bus, which is part of L1. The star topology is preserved.

### The Event Handler

For cases where multiple systems might respond to the same event and the order matters, the Event Handler bus provides:
- Priority ordering (which handler runs first)
- Lifecycle policies (singleton handlers, cached handlers, ephemeral handlers)
- Telemetry (which handlers fired, how long they took)

The Event Handler is also part of L1, so all plugins can use it without L2-to-L2 coupling.

### When Communication Is Not Enough

The three exceptions exist precisely because the message bus cannot solve every coordination problem. When System A needs a synchronous, deterministic answer from System B before proceeding -- not an eventual notification, but a guaranteed state query -- the message bus introduces unacceptable timing risk. That is when a direct dependency is justified.

The rule is: **if the message bus can solve it, use the message bus. If it cannot, justify the exception.**

---

## The Practical Benefits

### Build Time

In a web topology, adding a new module can increase compile times for modules that transitively depend on it. In a star topology, adding a new L2 module increases compile time by exactly the new module's own compilation cost. No existing module recompiles.

### Debugging

When a bug appears in the Save system, the debugging surface is: the Save plugin's code and L1's code. That is it. No other L2 plugin can cause a bug in Save because no other L2 plugin can affect Save's execution. The star topology creates natural fault isolation.

### Onboarding

A new team member who needs to work on the Audio system reads: the Audio plugin and L1. They do not need to understand Save, GameFlow, PSO, or Loading. Each spoke of the star is a self-contained codebase that can be understood independently.

### Versioning

If a bug fix only affects the Audio plugin, only the Audio plugin changes. No other L2 plugin's version number advances. The star topology makes it possible to track changes at the plugin level, not the framework level.

---

## Summary: Why Star Topology Matters

Most UE5 frameworks optimize for features first and modularity second. PGX inverts the priority. The star topology is the architectural constraint that makes everything else possible:

- Independent distribution of any plugin
- Clean removal without cascading failures
- Linear build time scaling
- Predictable dependency graph for any team size
- CI-enforceable structural integrity
- Natural fault isolation for debugging
- Self-contained codebases for onboarding

The cost is three validated exceptions and the discipline to route all cross-plugin communication through the L1 message bus. For 13 production systems and counting, that cost has been worth it.

---

## Resumen en Espanol

La topologia estrella es la decision arquitectonica fundamental de PGX. Cada plugin L2 depende unicamente de L1 Core Runtime, sin dependencias L2-a-L2, con exactamente 3 excepciones validadas (Loading necesita GameFlow y PSO para transiciones seguras, PSO necesita GameFlow para activar pipelines). Esta topologia esta reforzada a nivel de build system, manifiesto de workspace, y script de validacion CI. El resultado practico es que cualquier plugin L2 puede ser eliminado o distribuido independientemente sin afectar al resto del framework. La comunicacion entre plugins se realiza a traves del Message Bus de L1, un sistema pub/sub asincronico que desacopla completamente al emisor del receptor. Los modulos Editor tienen reglas mas permisivas -- pueden referenciar modulos Runtime de L2 para crear factories, inspectores y type actions, pero esta referencia solo existe en el editor, nunca en el build de distribucion. Con 13 sistemas en produccion y 14 mas scaffolded, la topologia ha mantenido su integridad sin necesidad de nuevas excepciones.
