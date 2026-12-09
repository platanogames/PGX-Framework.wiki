<!-- PGX-WIKI-ES/1 source=es/Editor-Tools.md source-sha256=79ec3bdb686ff101853186941bb51e74624411f04ba68ea8a8c85337b682156b body-sha256=6af8ae84928c30a588b84cf4574b8f2405c54afa4a0c87fb30861d9eb67d1a7a -->
# PGXEditorTools

Centro de inspectores y herramientas de los sistemas seleccionados.

<!-- pgx-docs:guide-pgxeditortools -->
## Arquitectura del plugin

[English](Editor-Tools) · [Todos los plugins](ES-Public-Plugin-Matrix).

Centro de inspectores y herramientas de los sistemas seleccionados.

PGXEditorTools: 1 módulo declarado y 8 dependencias de plugin habilitadas en su descriptor. No es un orden de ejecución.

```mermaid
flowchart LR
  accTitle: Arquitectura de PGXEditorTools
  accDescr: PGXEditorTools: 1 módulo declarado y 8 dependencias de plugin habilitadas en su descriptor. No es un orden de ejecución.
  P["PGXEditorTools"]
  M0["PGXEditorToolsEditor"]
  P -->|Editor| M0
  D0["PGXCore"]
  P -. depende de .-> D0
  D1["PGXVersionControl"]
  P -. depende de .-> D1
  D2["PGXGameFlow"]
  P -. depende de .-> D2
  D3["PGXSave"]
  P -. depende de .-> D3
  D4["PGXPSO"]
  P -. depende de .-> D4
  D5["PGXLoading"]
  P -. depende de .-> D5
  D6["PGXMGOS"]
  P -. depende de .-> D6
  D7["PGXAudio"]
  P -. depende de .-> D7
```

[Abrir SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxeditortools.svg) · [Fuente Mermaid](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxeditortools.mmd).

Línea continua: módulo declarado y tipo Unreal. Línea discontinua: dependencia de otro plugin. No es un orden de ejecución.

| Módulo | Tipo | Fase del descriptor |
|---|---|---|
| `PGXEditorToolsEditor` | Editor | Default |

Dependencias de plugin: `PGXCore`, `PGXVersionControl`, `PGXGameFlow`, `PGXSave`, `PGXPSO`, `PGXLoading`, `PGXMGOS`, `PGXAudio`.

**Alcance de la candidata.** Es una capa del editor, no del runtime empaquetado.

La documentación de la candidata no cambia la descarga publicada de v0.1.1.
<!-- /pgx-docs:guide-pgxeditortools -->
