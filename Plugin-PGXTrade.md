# PGXTrade

Offers, reputation, information, promises and transaction records.

<!-- pgx-docs:guide-pgxtrade -->
## Plugin architecture

[Español](ES-Plugin-PGXTrade) · [All plugins](Public-Plugin-Matrix).

Offers, reputation, information, promises and transaction records.

PGXTrade: 2 declared modules and 1 enabled plugin dependency in its descriptor. This is not an execution order.

```mermaid
flowchart LR
  accTitle: Architecture of PGXTrade
  accDescr: PGXTrade: 2 declared modules and 1 enabled plugin dependency in its descriptor. This is not an execution order.
  P["PGXTrade"]
  M0["PGXTradeRuntime"]
  P -->|Runtime| M0
  M1["PGXTradeEditor"]
  P -->|Editor| M1
  D0["PGXCore"]
  P -. requires .-> D0
```

[Open full SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxtrade.svg) · [Mermaid source](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxtrade.mmd).

Solid lines: declared modules and their Unreal types. Dotted lines: plugin dependencies. Not an execution order.

| Module | Type | Descriptor phase |
|---|---|---|
| `PGXTradeRuntime` | Runtime | Default |
| `PGXTradeEditor` | Editor | Default |

Plugin dependencies: `PGXCore`.

**Candidate scope.** Does not transfer external items or currency.

### Entry points

- `UPGXTradeSubsystem` — `Plugins/PGXTrade/Source/PGXTradeRuntime/Public/PGXTradeSubsystem.h`
- `UPGXTradeBlueprintLibrary` — `Plugins/PGXTrade/Source/PGXTradeRuntime/Public/PGXTradeBlueprintLibrary.h`
- `UPGXTradeTestUtility` — `Plugins/PGXTrade/Source/PGXTradeRuntime/Public/PGXTradeTestUtility.h`

Source guide for **PGX v0.2.0 Development Preview**. Check the release files and validation boundary for your engine patch.
<!-- /pgx-docs:guide-pgxtrade -->
