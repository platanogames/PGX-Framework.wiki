# PGXEnvironment

Zonas, semillas definidas por el proyecto, umbrales, severidad y modificadores.

<!-- pgx-docs:guide-pgxenvironment -->
## Arquitectura del plugin

[English](../Plugin-PGXEnvironment) · [Todos los plugins](Public-Plugin-Matrix).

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

[Abrir SVG](../diagrams/es/pgxenvironment.svg) · [Fuente Mermaid](../diagrams/es/pgxenvironment.mmd).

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
