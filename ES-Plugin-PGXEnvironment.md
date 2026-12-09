<!-- PGX-WIKI-ES/1 source=es/Plugin-PGXEnvironment.md source-sha256=bc707f82db619f2f3e6c6aa2757a651801966e82ac4ef636556f0323be8ed765 body-sha256=cec3ed2fae9164502cb2686754c33c348a59ebda8dbe35620049e5b3d3a9c45f -->
# PGXEnvironment

Zonas, semillas definidas por el proyecto, umbrales, severidad y modificadores.

<!-- pgx-docs:guide-pgxenvironment -->
## Arquitectura del plugin

[English](Plugin-PGXEnvironment) · [Todos los plugins](ES-Public-Plugin-Matrix).

Zonas, semillas definidas por el proyecto, umbrales, severidad y modificadores.

PGXEnvironment: 1 módulo declarado y 1 dependencia de plugin habilitada en su descriptor. No es un orden de ejecución.

```mermaid
flowchart LR
  accTitle: Arquitectura de PGXEnvironment
  accDescr: PGXEnvironment: 1 módulo declarado y 1 dependencia de plugin habilitada en su descriptor. No es un orden de ejecución.
  P["PGXEnvironment"]
  M0["PGXEnvironmentRuntime"]
  P -->|Runtime| M0
  D0["PGXCore"]
  P -. depende de .-> D0
```

[Abrir SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxenvironment.svg) · [Fuente Mermaid](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxenvironment.mmd).

Línea continua: módulo declarado y tipo Unreal. Línea discontinua: dependencia de otro plugin. No es un orden de ejecución.

| Módulo | Tipo | Fase del descriptor |
|---|---|---|
| `PGXEnvironmentRuntime` | Runtime | Default |

Dependencias de plugin: `PGXCore`.

**Alcance de la candidata.** La cobertura de herramientas de editor y fachadas Blueprint es limitada.

### Puntos de entrada

- `UPGXEnvironmentSubsystem` — `Plugins/PGXEnvironment/Source/PGXEnvironmentRuntime/Public/PGXEnvironmentSubsystem.h`
- `UPGXEnvironmentBlueprintLibrary` — `Plugins/PGXEnvironment/Source/PGXEnvironmentRuntime/Public/PGXEnvironmentBlueprintLibrary.h`
- `UPGXEnvironmentTestUtility` — `Plugins/PGXEnvironment/Source/PGXEnvironmentRuntime/Public/PGXEnvironmentTestUtility.h`

Guía de las fuentes de **PGX v0.2.0 Development Preview**. Consulta los archivos de la versión y los límites de validación de tu parche.
<!-- /pgx-docs:guide-pgxenvironment -->
