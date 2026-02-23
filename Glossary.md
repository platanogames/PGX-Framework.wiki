# Glossary

Key terms used throughout PGX documentation.

---

## Architecture

- **Star Topology**: Architectural pattern where all feature plugins depend only on the core runtime, never on each other. This guarantees that any plugin can be removed without affecting the rest of the framework. PGX enforces this at the build system level with three documented, validated exceptions.

- **L1 / L2**: Layer 1 (Core Runtime) and Layer 2 (Feature Plugins). L1 contains the shared infrastructure that all systems depend on -- message bus, event handler, data registry, base classes, configuration, object pool. L2 contains domain-specific systems like Save, Audio, and GameFlow. L2 plugins depend on L1; they never depend on each other.

- **Three-Bus Model**: PGX's communication architecture, consisting of three complementary buses. The Message Bus handles one-to-many notifications (publish/subscribe). The Event Handler resolves one-to-one behavior requests with typed payloads. The Data Registry provides persistent shared state. Together, they eliminate the need for direct cross-plugin references.

- **Bridge Wiring**: Integration pattern connecting base classes to subsystems via delegates and message bus. When a base class (Actor, Component, etc.) performs a lifecycle action, bridge wiring ensures the relevant subsystems are notified without direct coupling.

- **Init Order**: The deterministic sequence in which PGX subsystems initialize. Profile loads first (platform detection), followed by GameFlow, Log, Save, PSO, Widget, Audio, Registry, Message, and EventHandler. This order is enforced and documented.

---

## Data Assets

- **Config DA (Configuration Data Asset)**: A Data Asset that holds system-level settings -- save slot configuration, audio mix profiles, PSO warm-up policies, loading screen timing. Each system discovers its Config DA automatically through the Asset Registry at initialization. One Config DA per system, one mental model.

- **Object DA (Object Data Asset)**: A Data Asset that represents game content -- an item definition, a sound definition, a level flow descriptor. Object DAs are the building blocks of your game's content, referenced by Config DAs and subsystems.

- **Construction DA**: A specialized Data Asset that defines how an actor type is assembled -- which components to attach, which configuration to apply, which tags to assign, which classes to use. The framework provides 8 Construction DA types covering actors, components, widgets, game modes, and more.

---

## Editor

- **NomadTab**: An Unreal Editor dockable panel that can be placed anywhere in the editor layout. PGX registers 23 custom NomadTabs, each providing a specialized inspector or tool for a specific system.

- **Quick Access Pin**: A toolbar shortcut that opens a specific inspector panel with one click. PGX provides 19 pinnable quick access entries, configurable through Editor Settings.

- **Hub Dashboard**: A centralized panel showing cards for all implemented systems. Each card displays system status, key metrics, and a button to open the corresponding inspector. The Hub serves as the entry point for PGX editor navigation.

- **System Observer**: A live dashboard that polls all active subsystems and displays their current state, including initialization status, configuration, and key metrics. Useful for verifying that all systems are running correctly during development.

---

## Design Patterns

- **Class Override Pattern**: A mechanism that allows developers to specify their own custom class to replace a PGX default. The base class detects the override and yields automatically -- only one instance is ever created. This works identically from Blueprint (checkbox + class reference) and C++ (dropdown selection).

- **Progressive Disclosure**: A UX pattern applied across the entire framework. Simple, commonly-used properties are visible by default. Advanced properties are hidden under expandable sections. This mirrors Epic's own approach in the engine and ensures new users are not overwhelmed by configuration options they do not yet need.

- **Visual Token**: A named constant representing a color, font, spacing value, or other visual property. All PGX editor panels draw from a single source of truth for visual consistency. Over 60 tokens are defined, covering system-specific accent colors, standard font sizes, spacing units, and status indicators.

- **Atomic Widget**: A reusable Slate component built on the Visual Token system. PGX provides 11 atomic widget types (accent bars, section dividers, KPI chips, status badges, panel headers, footer bars, table rows, and more) used across all 23 panels. 167 instances are deployed throughout the editor.

- **UX Dogma**: One of 10 non-negotiable design rules governing all PGX editor panels. These cover information hierarchy, color usage, typography, interactivity, and visual consistency. Every panel is audited against these dogmas.

---

## Systems

- **Platform Budget**: A resource limit defined per platform per system. For example, the Audio system might allow 64 concurrent sounds on PC but only 32 on a handheld console. Budgets are defined in a platform configuration asset and enforced at runtime by each subsystem.

- **Domain Renderer**: A Log system component that provides custom visualization for a specific system's log entries. Each of the 13 implemented systems has its own domain renderer, transforming raw log data into structured, color-coded displays with system-specific context.

- **GameplayTag Branch**: A hierarchical tag namespace owned by a specific system. Tags are organized as trees (e.g., the Audio system owns everything under its audio branch, the Save system owns everything under its save branch). Branch ownership is enforced in the editor through tag picker filtering.

---

## Tooling

- **Simulation Harness**: A tool that injects realistic test data across all 13 implemented systems. It populates save slots, game flow states, audio playback, PSO pipelines, and more -- approximately 160 API calls covering 90% of the framework's surface. Used for evaluating editor panels, testing system interactions, and demonstrating the framework.

- **Audit Doctrine**: A set of 13 code quality rules covering aspects that automated static analysis cannot detect -- architectural compliance, naming conventions, documentation completeness, delegate lifecycle safety, and editor wiring integrity.

- **Agent Bridge**: An HTTP-based automation interface that allows external tools to perform editor operations programmatically. Supports asset creation, duplication, renaming, and deletion through authenticated REST endpoints.

- **Scaffold**: An automated project scaffolding tool that creates folder structures, Data Assets, and starter configurations from built-in or custom templates. Provides a guided three-phase workflow with undo support.

---

## Quality

- **Definition of Done**: The checklist every PGX system must pass before being marked as complete. Includes compilation with zero warnings, all 15 per-system deliverables, documentation (AI and human), editor wiring (13-item checklist), console commands, and compliance with all engineering rules.

- **Panel Audit**: A structured review of an editor panel's UX quality, measuring information hierarchy, visual consistency, interactivity, and adherence to UX Dogmas. All 22 auditable panels have been reviewed and scored.

- **Per-System Deliverables**: The 15 items every implemented system must provide: types, subsystem, delegates, configuration, tags, console commands, Blueprint library, test utility, inspector panel, factories, toolbar entry, architecture documentation, usage guide, testing guide, and inspector guide.

---

## Resumen en Espanol

Este glosario define los terminos clave utilizados en la documentacion de PGX. Incluye conceptos arquitectonicos (Star Topology, Three-Bus Model, Bridge Wiring), tipos de Data Assets (Config DA, Object DA, Construction DA), patrones de diseno (Class Override, Progressive Disclosure, Visual Token), y terminologia de herramientas (Simulation Harness, Audit Doctrine, Scaffold). Cada termino refleja decisiones de diseno intencionales documentadas a lo largo del framework.
