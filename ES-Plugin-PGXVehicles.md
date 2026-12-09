<!-- PGX-WIKI-ES/1 source=es/Plugin-PGXVehicles.md source-sha256=3201af07c50449250865223a9fe3d00096ef4aba476ced587d9801e1c141d11a body-sha256=c5e11287a3fe7b3e5ae95dac32c2d87843280ed36035ae9187ac5f22371089d2 -->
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

Guía de las fuentes de **PGX v0.2.0 Development Preview**. Consulta los archivos de la versión y los límites de validación de tu parche.
<!-- /pgx-docs:guide-pgxvehicles -->
