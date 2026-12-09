<!-- PGX-WIKI-ES/1 source=es/Plugin-PGXSpawn.md source-sha256=a1cb891c41539109e4777da531c62fa70d852ec3b50500edf61983661340d7db body-sha256=8983a8eda5e2c3909346de510530fdf1f374537636db86dc2404ddc0b4d2270c -->
# PGXSpawn

Creación y pooling de actores, solicitudes, presupuestos y contabilidad de oleadas.

<!-- pgx-docs:guide-pgxspawn -->
## Arquitectura del plugin

[English](Plugin-PGXSpawn) · [Todos los plugins](ES-Public-Plugin-Matrix).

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

[Abrir SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxspawn.svg) · [Fuente Mermaid](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxspawn.mmd).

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

La documentación de la candidata no cambia la descarga publicada de v0.1.1.
<!-- /pgx-docs:guide-pgxspawn -->
