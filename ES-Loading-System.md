<!-- PGX-WIKI-ES/1 source=es/Loading-System.md source-sha256=1a4037fd0df6c128d218870c2570f6eee5a3f80bfbc8d0332dcedb29b8201c17 body-sha256=cc60ef9a060d0658af3644c0e4f375f3891cd1002ae2a231c89868f6bd8a1ea1 -->
# PGXLoading

Presentación de carga, streaming y seguimiento de progreso.

<!-- pgx-docs:guide-pgxloading -->
## Arquitectura del plugin

[English](Loading-System) · [Todos los plugins](ES-Public-Plugin-Matrix).

Presentación de carga, streaming y seguimiento de progreso.

PGXLoading: 2 módulos declarados y 1 dependencia de plugin habilitada en su descriptor. No es un orden de ejecución.

```mermaid
flowchart LR
  accTitle: Arquitectura de PGXLoading
  accDescr: PGXLoading: 2 módulos declarados y 1 dependencia de plugin habilitada en su descriptor. No es un orden de ejecución.
  P["PGXLoading"]
  M0["PGXLoadingRuntime"]
  P -->|Runtime| M0
  M1["PGXLoadingEditor"]
  P -->|Editor| M1
  D0["PGXCore"]
  P -. depende de .-> D0
```

[Abrir SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxloading.svg) · [Fuente Mermaid](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxloading.mmd).

Línea continua: módulo declarado y tipo Unreal. Línea discontinua: dependencia de otro plugin. No es un orden de ejecución.

| Módulo | Tipo | Fase del descriptor |
|---|---|---|
| `PGXLoadingRuntime` | Runtime | Default |
| `PGXLoadingEditor` | Editor | Default |

Dependencias de plugin: `PGXCore`.

**Alcance de la candidata.** No se da por comprobada la cobertura de todas las plataformas empaquetadas.

### Puntos de entrada

- `UPGXLevelFlowSubsystem` — `Plugins/PGXLoading/Source/PGXLoadingRuntime/Public/PGXLevelFlowSubsystem.h`
- `UPGXLoadingSubsystem` — `Plugins/PGXLoading/Source/PGXLoadingRuntime/Public/PGXLoadingSubsystem.h`
- `UPGXLevelFlowBlueprintLibrary` — `Plugins/PGXLoading/Source/PGXLoadingRuntime/Public/PGXLevelFlowBlueprintLibrary.h`

Guía de las fuentes de **PGX v0.2.0 Development Preview**. Consulta los archivos de la versión y los límites de validación de tu parche.
<!-- /pgx-docs:guide-pgxloading -->
