# PGXInteraction

Registro explícito y selección de objetivos, indicaciones y ciclo de acciones.

<!-- pgx-docs:guide-pgxinteraction -->
## Arquitectura del plugin

[English](../Plugin-PGXInteraction) · [Todos los plugins](Public-Plugin-Matrix).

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

[Abrir SVG](../diagrams/es/pgxinteraction.svg) · [Fuente Mermaid](../diagrams/es/pgxinteraction.mmd).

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
