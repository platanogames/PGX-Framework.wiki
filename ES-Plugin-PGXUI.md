<!-- PGX-WIKI-ES/1 source=es/Plugin-PGXUI.md source-sha256=bd1ba8e56350e21a1b2d137f15e1eb6c7b792e937d1529c4bc2f191618d3e8c9 body-sha256=65daec8349a83628c9675fd557a7e2d88a053394651b456bfeb67847ed8a2fb1 -->
# PGXUI

Estado de la pila de pantallas, notificaciones y pool de widgets.

<!-- pgx-docs:guide-pgxui -->
## Arquitectura del plugin

[English](Plugin-PGXUI) · [Todos los plugins](ES-Public-Plugin-Matrix).

Estado de la pila de pantallas, notificaciones y pool de widgets.

PGXUI: 2 módulos declarados y 1 dependencia de plugin habilitada en su descriptor. No es un orden de ejecución.

```mermaid
flowchart LR
  accTitle: Arquitectura de PGXUI
  accDescr: PGXUI: 2 módulos declarados y 1 dependencia de plugin habilitada en su descriptor. No es un orden de ejecución.
  P["PGXUI"]
  M0["PGXUIRuntime"]
  P -->|Runtime| M0
  M1["PGXUIEditor"]
  P -->|Editor| M1
  D0["PGXCore"]
  P -. depende de .-> D0
```

[Abrir SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxui.svg) · [Fuente Mermaid](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxui.mmd).

Línea continua: módulo declarado y tipo Unreal. Línea discontinua: dependencia de otro plugin. No es un orden de ejecución.

| Módulo | Tipo | Fase del descriptor |
|---|---|---|
| `PGXUIRuntime` | Runtime | Default |
| `PGXUIEditor` | Editor | Default |

Dependencias de plugin: `PGXCore`.

**Alcance de la candidata.** No crea ni presenta automáticamente widgets de UMG.

### Puntos de entrada

- `UPGXUISubsystem` — `Plugins/PGXUI/Source/PGXUIRuntime/Public/PGXUISubsystem.h`
- `UPGXUIBlueprintLibrary` — `Plugins/PGXUI/Source/PGXUIRuntime/Public/PGXUIBlueprintLibrary.h`
- `UPGXUITestUtility` — `Plugins/PGXUI/Source/PGXUIRuntime/Public/PGXUITestUtility.h`

Guía de las fuentes de **PGX v0.2.0 Development Preview**. Consulta los archivos de la versión y los límites de validación de tu parche.
<!-- /pgx-docs:guide-pgxui -->
