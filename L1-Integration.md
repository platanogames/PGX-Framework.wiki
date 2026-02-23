# L1 Integration — Base Class Cohesion

> *"A base class that doesn't participate in the framework's systems is just a class with a fancy prefix."*

---

## The Problem

UE5 projects typically start by subclassing the engine's core gameplay classes: GameMode, PlayerController, Character, Pawn, GameState, PlayerState, HUD, Actor, Component. These subclasses become the foundation that every other piece of gameplay code builds on.

The problem emerges when you add framework systems. Your save system needs to know which actors participate in saving. Your game flow system needs to notify actors when states change. Your audio system needs actors to be able to request sounds. Your loading system needs actors to know when loading screens appear and dismiss.

Without integration, each of these connections must be wired manually. Every actor that participates in saving must implement the save interface and register itself. Every actor that listens to game flow changes must find the subsystem and bind a delegate. Every actor that needs loading awareness must subscribe to loading events.

Multiply by the number of actors in a typical project, multiply by the number of systems, and you have a combinatorial explosion of boilerplate. Each connection is simple. The aggregate is crippling.

---

## The Solution

PGX provides 10 base classes — one for each major UE5 gameplay class — pre-wired to all 13 framework subsystems. An actor that inherits from a PGX base class automatically participates in the framework's ecosystem with zero additional code.

The 10 base classes:

| Base Class | UE5 Equivalent | Key Integrations |
|------------|---------------|------------------|
| PGX Actor | AActor | Save, GameFlow, Message, EventHandler, Registry |
| PGX Character | ACharacter | Save, GameFlow, Audio (playback), LevelFlow, Loading |
| PGX Pawn | APawn | Save, GameFlow, Audio (playback), LevelFlow, Loading |
| PGX GameMode | AGameMode | GameFlow (lifecycle publishing), Save, Message |
| PGX PlayerController | APlayerController | Save, GameFlow, LevelFlow, Loading |
| PGX GameState | AGameState | Save, GameFlow, Message |
| PGX PlayerState | APlayerState | Save, GameFlow, Message |
| PGX HUD | AHUD | Loading (awareness), Audio |
| PGX Component | UActorComponent | Save, Message |
| PGX CoreHUD | AHUD variant | Loading, GameFlow, Audio |

---

## Per-Instance Configuration

The critical design decision: base class behavior is configured **per-instance in the Details panel**, not per-class in a Data Asset.

Each base class exposes 44 configurable properties directly on the instance:

### Save Participation
- **Participate in Save**: Boolean toggle — should this actor save/load data?
- **Save Domain**: Tag selecting which save domain this actor belongs to (only visible when save participation is enabled)

### Game Flow Awareness
- **Listen to Game Flow Changes**: Boolean toggle — should this actor receive notifications when game flow state changes?

### Level Transition Awareness
- **Listen to Level Transitions**: Boolean toggle — should this actor receive start/complete callbacks for level transitions?

### Loading Screen Awareness
- **Listen to Loading Screen State**: Boolean toggle — should this actor know when loading screens appear and dismiss?

### Audio
- **Default Sound Event Tag**: Tag for character/pawn classes — the default sound event this actor triggers

### Construction Override
- **Construction Data Asset**: Optional reference to a Construction Data Asset that provides additional configuration

All boolean toggles default to `false`. A freshly placed PGX actor participates in nothing — it behaves exactly like its UE5 base class. Each toggle the developer enables activates one integration channel. This is progressive disclosure at the instance level: start simple, add complexity as needed.

The save domain field demonstrates conditional visibility: it only appears in the Details panel when "Participate in Save" is checked. This prevents the developer from seeing irrelevant configuration.

---

## 79 Overridable Blueprint Events

Every framework integration point is exposed as an overridable Blueprint event. A Blueprint class that inherits from a PGX base class can override any of these events in the Event Graph without touching C++:

- **Lifecycle events**: When the actor initializes its PGX integrations, when it tears them down
- **Save events**: Before save (prepare data), after load (restore state)
- **Game flow events**: When the game flow state changes (with the new state as a parameter)
- **Level transition events**: When a transition starts, when it completes
- **Loading screen events**: When a loading screen appears, when it dismisses
- **Audio events**: Sound request and stop callbacks
- **Message events**: When a subscribed message arrives
- **Event handler events**: When a resolved event fires
- **Registry events**: When the data registry becomes ready

Each event has a default C++ implementation that provides the standard behavior. The Blueprint override can extend, modify, or replace that behavior. This is the standard UE5 pattern for Blueprint-extensible C++ classes, applied systematically across all 79 integration points.

---

## The Six Integration Phases

The base class integration was built in six phases, each adding a layer of subsystem connectivity:

### Phase 0 — Infrastructure

Shared logging, bridge message types (6 structured message types for cross-system communication), bridge tags (11 tags for lifecycle events), and end-play overrides in all 10 classes for proper cleanup.

### Phase 1 — Lifecycle and Profile

Automatic lifecycle logging (begin-play, end-play, initialization, shutdown), display name virtual for identification, and platform profile application. Every PGX actor announces itself when it enters the world and when it leaves.

### Phase 2 — Message Bus

Helper methods for broadcasting and listening to messages through the framework's pub/sub system. A listener handle collection on each base class ensures that all message subscriptions are properly cleaned up when the actor is destroyed (delegate lifecycle symmetry).

### Phase 3 — EventHandler and Data Registry

Event firing helpers, registry query helpers, and lifecycle event tags. The GameMode base class gains lifecycle helpers for match-started, match-ended, player-joined, player-left — common game events that other systems (auto-save, analytics, audio) can react to.

### Phase 4 — Construction Data Asset Expansion

The Construction Data Asset system (which maps Data Assets to base class types) gains new fields: save participation flags, game flow subscription toggles, level transition callbacks, and loading screen awareness. A new Data Asset type for actor-level construction provides fine-grained configuration.

### Phase 5 — L2 Bridge Wiring

The actual connections to L2 subsystems (Save, GameFlow, Audio, LevelFlow, Loading). Each connection is conditional on the per-instance properties:

- If `bParticipateInSave` is true, the actor registers with the save system during begin-play and unregisters during end-play
- If `bListenToGameFlowChanges` is true, the actor subscribes to game flow state change delegates
- If `bListenToLevelTransitions` is true, the actor subscribes to level transition delegates
- And so on for each integration channel

The bridge wiring reads from instance properties (the per-actor Details panel configuration), not from Data Assets. This means two instances of the same class can have different integration configurations — one character saves its state while another does not.

---

## Blueprint Reflection

All 10 base classes are fully subclassable from Blueprint:

- **BlueprintType**: Can be used as a variable type in Blueprint
- **Blueprintable**: Can be subclassed in the Blueprint editor
- **Per-instance properties**: All 44 configuration properties are `EditAnywhere` and `BlueprintReadWrite`
- **Overridable events**: All 79 events use the Native Event pattern — override in the Event Graph

A Blueprint developer can:

1. Create a new Blueprint subclass of any PGX base class
2. Check "Participate in Save" in the Defaults panel
3. Override the "On Pre Save" event to prepare data
4. Override the "On Post Load" event to restore state
5. Have a fully save-aware actor without writing any C++

The integration is type-safe: tag properties on the base class use metadata to restrict the tag picker to appropriate branches. The save domain field only shows save domain tags. The sound event field only shows audio event tags.

---

## Delegate Lifecycle Safety

Base class integration creates a specific risk: lots of delegate bindings. An actor that participates in save, game flow, level transitions, and loading has at least 4 delegate subscriptions. If any of these subscriptions is not properly unbound when the actor is destroyed, the delegate fires into freed memory.

PGX addresses this systematically:

1. All subscriptions are conditional (only bound if the corresponding boolean is true)
2. All bindings happen in begin-play, all unbindings in end-play
3. The message bus listener handles are collected in a list and bulk-unregistered
4. Save bridge teardown runs before message unregistration (order matters — save completion must fire before message handlers are removed)
5. A lifetime safety audit verified all binding patterns across all 10 base classes

---

## Star Topology Preservation

A critical constraint: PGX's base classes live in the L1 core plugin. The subsystems they integrate with live in L2 plugins. L1 cannot depend on L2 at the runtime module level — this would violate the star topology.

The solution: bridge wiring on the L1 side uses only interfaces and delegate bindings defined in L1. The L2 subsystems implement the actual behavior. The connection is made through the message bus (which lives in L1) or through interfaces that L1 defines and L2 implements.

No L2 headers are included in L1 code. The star topology is preserved.

---

## Resumen en Espanol

PGX proporciona 10 clases base (Actor, Character, Pawn, GameMode, PlayerController, GameState, PlayerState, HUD, Component, CoreHUD) pre-cableadas con los 13 subsistemas. La configuracion es por-instancia en el panel Details (44 propiedades editables): participacion en guardado, suscripcion a game flow, consciencia de transiciones de nivel, consciencia de pantallas de carga, tags de audio. Todos los booleanos por defecto en false — el actor se comporta como su clase UE5 base hasta que se activa cada canal. 79 eventos Blueprint sobreescribibles permiten extender el comportamiento desde el Event Graph sin tocar C++. Las 10 clases son completamente subclaseables desde Blueprint (BlueprintType + Blueprintable). El cableado de bridge lee propiedades de instancia (no Data Assets), permitiendo que dos instancias de la misma clase tengan diferentes configuraciones. La seguridad de delegates se garantiza con bindings condicionales en begin-play, unbindings en end-play, y una auditoria de lifetime safety verificada. La topologia estrella se preserva: L1 no incluye headers de L2.
