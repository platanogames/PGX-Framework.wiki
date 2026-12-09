<!-- PGX-WIKI-ES/1 source=es/Plugin-PGXTrade.md source-sha256=6f60f3c9d4056ee0c173fe4eb73b159a0f05e2e3dfad140d56abb446b26d618d body-sha256=0d51430fd085fe74b8c6e43d3ccdd4f0bf373ca87639a70582b7228bbb7ab4fb -->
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

Guía de las fuentes de **PGX v0.2.0 Development Preview**. Consulta los archivos de la versión y los límites de validación de tu parche.
<!-- /pgx-docs:guide-pgxtrade -->
