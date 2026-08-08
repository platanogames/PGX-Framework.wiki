# Plugin Topology

## Declared plugin graph

```mermaid
graph TD
  Core[PGXCore]
  Audio[PGXAudio] --> Core
  Flow[PGXGameFlow] --> Core
  Loading[PGXLoading] --> Core
  MGOS[PGXMGOS] --> Core
  PSO[PGXPSO] --> Core
  Save[PGXSave] --> Core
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
```

Engine plugin edges are not shown above: Core uses SlateIM and StructUtils,
Audio uses AudioModulation, and Tutorials uses EditorScriptingUtilities.

## What the graph means

- Runtime feature plugins depend on Core rather than on one another.
- PGXEditorTools is a leaf aggregator for editor inspection, not a runtime hub.
- Features can exchange messages through Core without adding a sibling runtime
  module dependency.
- Removing or selecting a plugin must follow descriptors and build rules; this
  preview does not promise arbitrary plugin combinations.

## Content boundary

PGXDocs and PGXPSO are the only descriptors in this candidate that declare
`CanContainContent=true`. The remaining plugins are source/configuration plugins
according to their current descriptors.
