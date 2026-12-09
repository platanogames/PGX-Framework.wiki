# PGX Framework Wiki

> **Development Preview (`0.x`):** PGX is open for architecture and API
> evaluation while development continues. Breaking changes are possible and the
> current preview is not recommended for production projects.

PGX is a set of C++ plugins for Unreal Engine 5. It extends Unreal subsystems,
Data Assets, Gameplay Tags, Blueprint APIs and editor tooling without replacing
the engine's native models.

[Español](ES-Home) · [Repository](https://github.com/platanogames/PGX-Framework)
· [Getting Started](Getting-Started) · [Plugin Matrix](Public-Plugin-Matrix)

<!-- pgx-docs:find-guides -->
**Plugin documentation:** [guides and diagrams for all 26 plugins](Public-Plugin-Matrix). For in-memory state versus persisted data, open [PGXSave](Save-System).
<!-- /pgx-docs:find-guides -->

## PGX v0.2.0 Development Preview: what was verified

PGX provides the infrastructure inside Unreal; you build the gameplay. PGX v0.2.0 includes 26 plugins and 48 modules for saves, configuration, audio, state flow and other reusable systems. On Windows, Editor and Shipping built for UE **5.6.1, 5.7.4 and 5.8.4**, with **421/421 public tests passing on each engine**. All 95 release-tool tests passed as well. A headless sample launch does not certify rendering or player input.

Download the source ZIP for development. [Source ZIP](https://github.com/platanogames/PGX-Framework/releases/download/v0.2.0/PGX-Framework-v0.2.0-Sources.zip) · We are preparing a usable demo with everything new in v0.2.0, which we will publish together with the harness so you can try it out. The full [changelog](https://github.com/platanogames/PGX-Framework/blob/release/CHANGELOG.md), with all improvements and fixes, is already published.

## Version and engine paths

- [`PGX v0.1.1 · Unreal Engine 5.7.4`](https://github.com/platanogames/PGX-Framework/tree/release) — `versions/pgx-v0.1.1/ue-5.7.4/`, patch-precise and fully validated.
- [`PGX v0.1.0 · Unreal Engine 5.6`](https://github.com/platanogames/PGX-Framework/tree/release) — `versions/pgx-v0.1.0/ue-5.6/`, minor-version precision; no exact 5.6 patch was recorded.

## Included in v0.1.1

The `v0.1.1` Development Preview contains **26 plugins and 48 modules** in one
compatible constellation. It lives under `versions/pgx-v0.1.1/ue-5.7.4/` on the single
`release` branch.

- **Foundation:** PGXCore.
- **Established preview systems:** Audio, Game Flow, Loading, MGOS, PSO and Save.
- **Functional previews:** Ability, Crafting, Input, Interaction, Inventory,
  Spawn and Trade.
- **Structured or early previews:** AI, Camera, Colony, Environment, UI and
  Vehicles. Their APIs and state models are inspectable, but central gameplay
  behavior remains incomplete.
- **Editor and verification tools:** Docs, Editor Tools, Scaffold, Simulation
  Harness, Tutorials and Version Control.

Online, Multiplayer, Materials, VFX, Animation and Cinematic are outside this
snapshot.

## Architecture in one diagram

```mermaid
graph TD
  Core[PGXCore]
  Established[Established systems] --> Core
  Functional[Functional previews] --> Core
  Structured[Structured previews] --> Core
  Tools[Editor tools] --> Core
  Harness[PGXSimHarness] --> Tools
  Harness --> Established
  Harness --> Functional
```

Feature runtime modules generally depend inward on Core. Cross-system
coordination uses Core messages, Gameplay Tags, interfaces and registries.
Editor aggregators may depend on selected feature modules without becoming
runtime hubs.

## Where to start

1. Read [Development Preview and Release Model](Development-Preview-and-Release-Model).
2. Follow [Getting Started](Getting-Started).
3. Open the ready-to-use `Samples/PGXDemo` project.
4. Inspect the [Public Plugin Matrix](Public-Plugin-Matrix).
5. Review [Early Preview Plugins](Early-Preview-Plugins).
6. Read [Simulation Harness](Simulation-Harness) and [Known Issues](Known-Issues).

## Historical verification: v0.1.1

The exported candidate passed 792/792 Editor build actions, 414/414 Game build
actions, 242/242 Editor Automation tests, 115/115 Game Automation tests and 3/3
`PGX.Demo` tests on Unreal Engine 5.7.4 with Windows Development targets. See
[Build and Validation](Build-and-Validation) for the limits of those results.
