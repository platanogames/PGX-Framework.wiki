<!-- PGX-WIKI-ES/1 source=es/Plugin-Topology.md source-sha256=24cf43669304a5b893d83c054db87d3b753c024e9e6424963f289959c895f616 body-sha256=99c3ec40a8d47156c5fb47eada3e59f9393dabab50e082c9b657669d09830ab7 -->
# Topología de plugins

[English](Plugin-Topology)

```mermaid
graph TD
  Core[PGXCore]
  Ability[PGXAbility] --> Core
  AI[PGXAI] --> Core
  Audio[PGXAudio] --> Core
  Camera[PGXCamera] --> Core
  Colony[PGXColony] --> Core
  Crafting[PGXCrafting] --> Core
  Environment[PGXEnvironment] --> Core
  Flow[PGXGameFlow] --> Core
  Input[PGXInput] --> Core
  Interaction[PGXInteraction] --> Core
  Inventory[PGXInventory] --> Core
  Loading[PGXLoading] --> Core
  MGOS[PGXMGOS] --> Core
  PSO[PGXPSO] --> Core
  Save[PGXSave] --> Core
  Spawn[PGXSpawn] --> Core
  Trade[PGXTrade] --> Core
  UI[PGXUI] --> Core
  Vehicles[PGXVehicles] --> Core
  Docs[PGXDocs] --> Core
  Scaffold[PGXScaffold] --> Core
  Tutorials[PGXTutorials] --> Core
  VC[PGXVersionControl] --> Core
  Tools[PGXEditorTools] --> Core
  Tools --> Audio
  Tools --> Flow
  Tools --> Loading
  Tools --> MGOS
  Tools --> PSO
  Tools --> Save
  Tools --> VC
  Harness[PGXSimHarness] --> Core
  Harness --> Tools
  Harness --> Docs
```

El diagrama omite algunas dependencias de agregación del editor. Los descriptores
`.uplugin` y los archivos `Build.cs` son la referencia exacta.

PGXEditorTools agrega inspectores y no coordina la ejecución. PGXSimHarness es
exclusivo del editor y depende de los sistemas que inspecciona. El conjunto de
26 plugins es el límite seleccionado y superó las compilaciones documentadas;
no se consideran validados subconjuntos arbitrarios.

Online, Multiplayer, Materials, VFX, Animation y Cinematic quedan fuera de esta
instantánea.
