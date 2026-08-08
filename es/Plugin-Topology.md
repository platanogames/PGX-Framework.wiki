# Topología de plugins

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

PGXEditorTools agrega inspectores. No es un centro de coordinación durante la
ejecución. La constelación completa es el límite compilado actualmente; no se
prometen combinaciones arbitrarias.
