<!-- PGX-WIKI-ES/1 source=es/Plugin-PGXColony.md source-sha256=58097a471cdbd83abc519ee05f85c41fc9c694b18570432c726273c837f9a497 body-sha256=5c3b4a26f9ba7dcc3a544933443cef80005eab5d42840879ca9b7d9702fade42 -->
# PGXColony

Registro de supervivientes, identificadores, configuración y etiquetas.

<!-- pgx-docs:guide-pgxcolony -->
## Arquitectura del plugin

[English](Plugin-PGXColony) · [Todos los plugins](ES-Public-Plugin-Matrix).

Registro de supervivientes, identificadores, configuración y etiquetas.

PGXColony: 1 módulo declarado y 1 dependencia de plugin habilitada en su descriptor. No es un orden de ejecución.

```mermaid
flowchart LR
  accTitle: Arquitectura de PGXColony
  accDescr: PGXColony: 1 módulo declarado y 1 dependencia de plugin habilitada en su descriptor. No es un orden de ejecución.
  P["PGXColony"]
  M0["PGXColonyRuntime"]
  P -->|Runtime| M0
  D0["PGXCore"]
  P -. depende de .-> D0
```

[Abrir SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxcolony.svg) · [Fuente Mermaid](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxcolony.mmd).

Línea continua: módulo declarado y tipo Unreal. Línea discontinua: dependencia de otro plugin. No es un orden de ejecución.

| Módulo | Tipo | Fase del descriptor |
|---|---|---|
| `PGXColonyRuntime` | Runtime | Default |

Dependencias de plugin: `PGXCore`.

**Alcance de la candidata.** No simula asentamientos, necesidades ni trabajos.

### Puntos de entrada

- `UPGXColonySubsystem` — `Plugins/PGXColony/Source/PGXColonyRuntime/Public/PGXColonySubsystem.h`
- `UPGXColonyTestUtility` — `Plugins/PGXColony/Source/PGXColonyRuntime/Public/PGXColonyTestUtility.h`
- `UPGXColonySettings` — `Plugins/PGXColony/Source/PGXColonyRuntime/Public/PGXColonySettings.h`

La documentación de la candidata no cambia la descarga publicada de v0.1.1.
<!-- /pgx-docs:guide-pgxcolony -->
