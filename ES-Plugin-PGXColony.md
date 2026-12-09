<!-- PGX-WIKI-ES/1 source=es/Plugin-PGXColony.md source-sha256=0baff657f66cfc3947468cf3fc461ad2f08c4adadb37e5ea0056f36dda121c3d body-sha256=6083fe519910c7703f8d5499ac892c954a104544be090b0b9b74841aa426eceb -->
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

Guía de las fuentes de **PGX v0.2.0 Development Preview**. Consulta los archivos de la versión y los límites de validación de tu parche.
<!-- /pgx-docs:guide-pgxcolony -->
