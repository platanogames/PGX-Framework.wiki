<!-- PGX-WIKI-ES/1 source=es/Plugin-PGXTrade.md source-sha256=16bce9a5df6d2d291c6f764680e38ae3766d3e7d9ab1a8cd8cbefdb98d40203b body-sha256=ab10d049861d232795f8810ac6eb92dc8c1b7c3998b20b8e0ca42de58c5f57e1 -->
# PGXTrade

Ofertas, reputación, promesas y registro de transacciones.

<!-- pgx-docs:guide-pgxtrade -->
## Arquitectura del plugin

[English](Plugin-PGXTrade) · [Todos los plugins](ES-Public-Plugin-Matrix).

Ofertas, reputación, promesas y registro de transacciones.

PGXTrade: 2 módulos declarados y 1 dependencia de plugin habilitada en su descriptor. No es un orden de ejecución.

```mermaid
flowchart LR
  accTitle: Arquitectura de PGXTrade
  accDescr: PGXTrade: 2 módulos declarados y 1 dependencia de plugin habilitada en su descriptor. No es un orden de ejecución.
  P["PGXTrade"]
  M0["PGXTradeRuntime"]
  P -->|Runtime| M0
  M1["PGXTradeEditor"]
  P -->|Editor| M1
  D0["PGXCore"]
  P -. depende de .-> D0
```

[Abrir SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxtrade.svg) · [Fuente Mermaid](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxtrade.mmd).

Línea continua: módulo declarado y tipo Unreal. Línea discontinua: dependencia de otro plugin. No es un orden de ejecución.

| Módulo | Tipo | Fase del descriptor |
|---|---|---|
| `PGXTradeRuntime` | Runtime | Default |
| `PGXTradeEditor` | Editor | Default |

Dependencias de plugin: `PGXCore`.

**Alcance de la candidata.** No transfiere objetos ni moneda de sistemas externos.

### Puntos de entrada

- `UPGXTradeSubsystem` — `Plugins/PGXTrade/Source/PGXTradeRuntime/Public/PGXTradeSubsystem.h`
- `UPGXTradeBlueprintLibrary` — `Plugins/PGXTrade/Source/PGXTradeRuntime/Public/PGXTradeBlueprintLibrary.h`
- `UPGXTradeTestUtility` — `Plugins/PGXTrade/Source/PGXTradeRuntime/Public/PGXTradeTestUtility.h`

La documentación de la candidata no cambia la descarga publicada de v0.1.1.
<!-- /pgx-docs:guide-pgxtrade -->
