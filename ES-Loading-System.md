<!-- PGX-WIKI-ES/1 source=es/Loading-System.md source-sha256=76822e97b25adf181fe4304ab4b33e9933eef1118d60f904b9efb30e3f0da294 body-sha256=c9149990a4d9b90ee792fad6095ab6a8250425a8eecaa13c5bae0942fad2f776 -->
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

La documentación de la candidata no cambia la descarga publicada de v0.1.1.
<!-- /pgx-docs:guide-pgxloading -->
