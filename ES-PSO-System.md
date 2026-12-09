<!-- PGX-WIKI-ES/1 source=es/PSO-System.md source-sha256=7847415d7369fc3c4eb4e2765a147c42d175c997cc8905bf8c9298294241ca29 body-sha256=7379a1c38e4dade4e66908d20ef2505be076939dda5cf348816c5af76316f1ea -->
# PGXPSO

Precalentamiento de PSO por contexto, lotes y eliminación de duplicados.

<!-- pgx-docs:guide-pgxpso -->
## Arquitectura del plugin

[English](PSO-System) · [Todos los plugins](ES-Public-Plugin-Matrix).

Precalentamiento de PSO por contexto, lotes y eliminación de duplicados.

PGXPSO: 2 módulos declarados y 1 dependencia de plugin habilitada en su descriptor. No es un orden de ejecución.

```mermaid
flowchart LR
  accTitle: Arquitectura de PGXPSO
  accDescr: PGXPSO: 2 módulos declarados y 1 dependencia de plugin habilitada en su descriptor. No es un orden de ejecución.
  P["PGXPSO"]
  M0["PGXPSORuntime"]
  P -->|Runtime| M0
  M1["PGXPSOEditor"]
  P -->|Editor| M1
  D0["PGXCore"]
  P -. depende de .-> D0
```

[Abrir SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxpso.svg) · [Fuente Mermaid](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxpso.mmd).

Línea continua: módulo declarado y tipo Unreal. Línea discontinua: dependencia de otro plugin. No es un orden de ejecución.

| Módulo | Tipo | Fase del descriptor |
|---|---|---|
| `PGXPSORuntime` | Runtime | Default |
| `PGXPSOEditor` | Editor | Default |

Dependencias de plugin: `PGXCore`.

**Alcance de la candidata.** Hay que validar los pipelines en cada plataforma del proyecto.

### Puntos de entrada

- `UPGXPSOSubsystem` — `Plugins/PGXPSO/Source/PGXPSORuntime/Public/PGXPSOSubsystem.h`
- `UPGXPSOBlueprintLibrary` — `Plugins/PGXPSO/Source/PGXPSORuntime/Public/PGXPSOBlueprintLibrary.h`
- `UPGXPSOTestUtility` — `Plugins/PGXPSO/Source/PGXPSORuntime/Public/PGXPSOTestUtility.h`

Guía de las fuentes de **PGX v0.2.0 Development Preview**. Consulta los archivos de la versión y los límites de validación de tu parche.
<!-- /pgx-docs:guide-pgxpso -->
