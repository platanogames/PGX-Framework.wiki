<!-- PGX-WIKI-ES/1 source=es/Plugin-PGXVehicles.md source-sha256=894da40c8d8a75a7c6f93fa303ffe3e2d9fb5516e2349eff77ac63aacdd81bd6 body-sha256=79748a94956867c9f44bec0e5519e8b7a3f3c161ba167cebc39599f5b078b2cb -->
# PGXVehicles

Registro y estado de vehículos: reclamar, aparcar, repostar y reparar.

<!-- pgx-docs:guide-pgxvehicles -->
## Arquitectura del plugin

[English](Plugin-PGXVehicles) · [Todos los plugins](ES-Public-Plugin-Matrix).

Registro y estado de vehículos: reclamar, aparcar, repostar y reparar.

PGXVehicles: 2 módulos declarados y 1 dependencia de plugin habilitada en su descriptor. No es un orden de ejecución.

```mermaid
flowchart LR
  accTitle: Arquitectura de PGXVehicles
  accDescr: PGXVehicles: 2 módulos declarados y 1 dependencia de plugin habilitada en su descriptor. No es un orden de ejecución.
  P["PGXVehicles"]
  M0["PGXVehiclesRuntime"]
  P -->|Runtime| M0
  M1["PGXVehiclesEditor"]
  P -->|Editor| M1
  D0["PGXCore"]
  P -. depende de .-> D0
```

[Abrir SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxvehicles.svg) · [Fuente Mermaid](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxvehicles.mmd).

Línea continua: módulo declarado y tipo Unreal. Línea discontinua: dependencia de otro plugin. No es un orden de ejecución.

| Módulo | Tipo | Fase del descriptor |
|---|---|---|
| `PGXVehiclesRuntime` | Runtime | Default |
| `PGXVehiclesEditor` | Editor | Default |

Dependencias de plugin: `PGXCore`.

**Alcance de la candidata.** No implementa conducción, física ni vinculación con el mundo.

### Puntos de entrada

- `UPGXVehiclesSubsystem` — `Plugins/PGXVehicles/Source/PGXVehiclesRuntime/Public/PGXVehiclesSubsystem.h`

La documentación de la candidata no cambia la descarga publicada de v0.1.1.
<!-- /pgx-docs:guide-pgxvehicles -->
