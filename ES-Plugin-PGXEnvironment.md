<!-- PGX-WIKI-ES/1 source=es/Plugin-PGXEnvironment.md source-sha256=476b0483762153ff0ff9d4f9aab210a2941526eca34104898a301aa844d47750 body-sha256=8245379bd6cc861eca2e41effbf8d7c07af24057965b2d1ccf0548bb25ef2329 -->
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

La documentación de la candidata no cambia la descarga publicada de v0.1.1.
<!-- /pgx-docs:guide-pgxenvironment -->
