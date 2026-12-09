<!-- PGX-WIKI-ES/1 source=es/Plugin-PGXCrafting.md source-sha256=2a46886dd8a57cffa71a23f9c9e46fb0c9bb31817628370540b4cd1e299abdc7 body-sha256=0625ed9f41232016b22ae86338986e643881e95183b93602ab0327ef50595845 -->
# PGXCrafting

Registro de recetas, validación, simulación y ciclo de trabajos.

<!-- pgx-docs:guide-pgxcrafting -->
## Arquitectura del plugin

[English](Plugin-PGXCrafting) · [Todos los plugins](ES-Public-Plugin-Matrix).

Registro de recetas, validación, simulación y ciclo de trabajos.

PGXCrafting: 2 módulos declarados y 1 dependencia de plugin habilitada en su descriptor. No es un orden de ejecución.

```mermaid
flowchart LR
  accTitle: Arquitectura de PGXCrafting
  accDescr: PGXCrafting: 2 módulos declarados y 1 dependencia de plugin habilitada en su descriptor. No es un orden de ejecución.
  P["PGXCrafting"]
  M0["PGXCraftingRuntime"]
  P -->|Runtime| M0
  M1["PGXCraftingEditor"]
  P -->|Editor| M1
  D0["PGXCore"]
  P -. depende de .-> D0
```

[Abrir SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxcrafting.svg) · [Fuente Mermaid](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxcrafting.mmd).

Línea continua: módulo declarado y tipo Unreal. Línea discontinua: dependencia de otro plugin. No es un orden de ejecución.

| Módulo | Tipo | Fase del descriptor |
|---|---|---|
| `PGXCraftingRuntime` | Runtime | Default |
| `PGXCraftingEditor` | Editor | Default |

Dependencias de plugin: `PGXCore`.

**Alcance de la candidata.** No modifica el inventario ni entrega resultados de gameplay por sí solo.

### Puntos de entrada

- `UPGXCraftingSubsystem` — `Plugins/PGXCrafting/Source/PGXCraftingRuntime/Public/PGXCraftingSubsystem.h`
- `UPGXCraftingBlueprintLibrary` — `Plugins/PGXCrafting/Source/PGXCraftingRuntime/Public/PGXCraftingBlueprintLibrary.h`

Guía de las fuentes de **PGX v0.2.0 Development Preview**. Consulta los archivos de la versión y los límites de validación de tu parche.
<!-- /pgx-docs:guide-pgxcrafting -->
