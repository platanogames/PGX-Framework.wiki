<!-- PGX-WIKI-ES/1 source=es/Plugin-PGXAI.md source-sha256=dcd84921fa7399184c8657cac1fed2184810890634803d1f77227071ffe91a84 body-sha256=48ff9361aa3b002cb10304f852128180e5da26ddfb7e26cd62a173e718931fb1 -->
# PGXAI

Registro de agentes de juego y ejecución y consulta de Behavior Trees.

<!-- pgx-docs:guide-pgxai -->
## Arquitectura del plugin

[English](Plugin-PGXAI) · [Todos los plugins](ES-Public-Plugin-Matrix).

Registro de agentes de juego y ejecución y consulta de Behavior Trees.

PGXAI: 2 módulos declarados y 1 dependencia de plugin habilitada en su descriptor. No es un orden de ejecución.

```mermaid
flowchart LR
  accTitle: Arquitectura de PGXAI
  accDescr: PGXAI: 2 módulos declarados y 1 dependencia de plugin habilitada en su descriptor. No es un orden de ejecución.
  P["PGXAI"]
  M0["PGXAIRuntime"]
  P -->|Runtime| M0
  M1["PGXAIEditor"]
  P -->|Editor| M1
  D0["PGXCore"]
  P -. depende de .-> D0
```

[Abrir SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxai.svg) · [Fuente Mermaid](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxai.mmd).

Línea continua: módulo declarado y tipo Unreal. Línea discontinua: dependencia de otro plugin. No es un orden de ejecución.

| Módulo | Tipo | Fase del descriptor |
|---|---|---|
| `PGXAIRuntime` | Runtime | Default |
| `PGXAIEditor` | Editor | Default |

Dependencias de plugin: `PGXCore`.

**Alcance de la candidata.** No es el asistente de programación. Percepción, planificación y coordinación de escuadras no están completas.

### Puntos de entrada

- `UPGXAISubsystem` — `Plugins/PGXAI/Source/PGXAIRuntime/Public/PGXAISubsystem.h`
- `UPGXPerceptionComponent` — `Plugins/PGXAI/Source/PGXAIRuntime/Public/PGXPerceptionComponent.h`
- `UPGXAIBlueprintLibrary` — `Plugins/PGXAI/Source/PGXAIRuntime/Public/PGXAIBlueprintLibrary.h`

Guía de las fuentes de **PGX v0.2.0 Development Preview**. Consulta los archivos de la versión y los límites de validación de tu parche.
<!-- /pgx-docs:guide-pgxai -->
