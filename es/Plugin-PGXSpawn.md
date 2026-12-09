# PGXSpawn

Creación y pooling de actores, solicitudes, presupuestos y contabilidad de oleadas.

<!-- pgx-docs:guide-pgxspawn -->
## Arquitectura del plugin

[English](../Plugin-PGXSpawn) · [Todos los plugins](Public-Plugin-Matrix).

Creación y pooling de actores, solicitudes, presupuestos y contabilidad de oleadas.

PGXSpawn: 2 módulos declarados y 1 dependencia de plugin habilitada en su descriptor. No es un orden de ejecución.

```mermaid
flowchart LR
  accTitle: Arquitectura de PGXSpawn
  accDescr: PGXSpawn: 2 módulos declarados y 1 dependencia de plugin habilitada en su descriptor. No es un orden de ejecución.
  P["PGXSpawn"]
  M0["PGXSpawnRuntime"]
  P -->|Runtime| M0
  M1["PGXSpawnEditor"]
  P -->|Editor| M1
  D0["PGXCore"]
  P -. depende de .-> D0
```

[Abrir SVG](../diagrams/es/pgxspawn.svg) · [Fuente Mermaid](../diagrams/es/pgxspawn.mmd).

Línea continua: módulo declarado y tipo Unreal. Línea discontinua: dependencia de otro plugin. No es un orden de ejecución.

| Módulo | Tipo | Fase del descriptor |
|---|---|---|
| `PGXSpawnRuntime` | Runtime | Default |
| `PGXSpawnEditor` | Editor | Default |

Dependencias de plugin: `PGXCore`.

**Alcance de la candidata.** La selección de puntos, el registro de volúmenes y varias condiciones no están completos.

### Puntos de entrada

- `UPGXSpawnSubsystem` — `Plugins/PGXSpawn/Source/PGXSpawnRuntime/Public/PGXSpawnSubsystem.h`
- `UPGXSpawnBlueprintLibrary` — `Plugins/PGXSpawn/Source/PGXSpawnRuntime/Public/UPGXSpawnBlueprintLibrary.h`
- `UPGXSpawnSettings` — `Plugins/PGXSpawn/Source/PGXSpawnRuntime/Public/PGXSpawnSettings.h`

Guía de las fuentes de **PGX v0.2.0 Development Preview**. Consulta los archivos de la versión y los límites de validación de tu parche.
<!-- /pgx-docs:guide-pgxspawn -->
