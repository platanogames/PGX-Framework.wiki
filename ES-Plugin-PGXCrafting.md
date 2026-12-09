<!-- PGX-WIKI-ES/1 source=es/Plugin-PGXCrafting.md source-sha256=ff62d872e64a920327321f1b4e7fbc9a09b5671ac792341d09999d2963f3d4a2 body-sha256=7fb821d6312721a93b6c53729cef91c0bfeacd6f33516a2dd6ce81d563b7f673 -->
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

La documentación de la candidata no cambia la descarga publicada de v0.1.1.
<!-- /pgx-docs:guide-pgxcrafting -->
