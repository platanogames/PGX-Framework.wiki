<!-- PGX-WIKI-ES/1 source=es/Plugin-PGXInteraction.md source-sha256=2816270eb45fd68415a021ae3b3458bed636d35807eb29061b83eb3395eeb15c body-sha256=38d110a7f2cd41256a5e4f3d1376c0da1d23ed81c4066510d7fe98a85a8cf378 -->
# PGXInteraction

Registro explícito y selección de objetivos, indicaciones y ciclo de acciones.

<!-- pgx-docs:guide-pgxinteraction -->
## Arquitectura del plugin

[English](Plugin-PGXInteraction) · [Todos los plugins](ES-Public-Plugin-Matrix).

Registro explícito y selección de objetivos, indicaciones y ciclo de acciones.

PGXInteraction: 2 módulos declarados y 1 dependencia de plugin habilitada en su descriptor. No es un orden de ejecución.

```mermaid
flowchart LR
  accTitle: Arquitectura de PGXInteraction
  accDescr: PGXInteraction: 2 módulos declarados y 1 dependencia de plugin habilitada en su descriptor. No es un orden de ejecución.
  P["PGXInteraction"]
  M0["PGXInteractionRuntime"]
  P -->|Runtime| M0
  M1["PGXInteractionEditor"]
  P -->|Editor| M1
  D0["PGXCore"]
  P -. depende de .-> D0
```

[Abrir SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxinteraction.svg) · [Fuente Mermaid](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxinteraction.mmd).

Línea continua: módulo declarado y tipo Unreal. Línea discontinua: dependencia de otro plugin. No es un orden de ejecución.

| Módulo | Tipo | Fase del descriptor |
|---|---|---|
| `PGXInteractionRuntime` | Runtime | Default |
| `PGXInteractionEditor` | Editor | Default |

Dependencias de plugin: `PGXCore`.

**Alcance de la candidata.** No detecta objetivos automáticamente mediante trazas o solapes.

### Puntos de entrada

- `UPGXInteractionComponent` — `Plugins/PGXInteraction/Source/PGXInteractionRuntime/Public/PGXInteractionComponent.h`
- `UPGXInteractionBlueprintLibrary` — `Plugins/PGXInteraction/Source/PGXInteractionRuntime/Public/PGXInteractionBlueprintLibrary.h`

Guía de las fuentes de **PGX v0.2.0 Development Preview**. Consulta los archivos de la versión y los límites de validación de tu parche.
<!-- /pgx-docs:guide-pgxinteraction -->
