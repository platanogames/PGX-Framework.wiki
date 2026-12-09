<!-- PGX-WIKI-ES/1 source=es/Plugin-PGXInventory.md source-sha256=3070aabac295e5c4bd5ed499f8c00de6c3288b238d5e4a60ff671ef82d64fa0f body-sha256=bd7818f78d0602a7e51352ebbfbbcb2f6963fad4c840264aac11f46c0adb1aaf -->
# PGXInventory

Añadir, retirar, apilar y transferir objetos con límites de peso y slots.

<!-- pgx-docs:guide-pgxinventory -->
## Arquitectura del plugin

[English](Plugin-PGXInventory) · [Todos los plugins](ES-Public-Plugin-Matrix).

Añadir, retirar, apilar y transferir objetos con límites de peso y slots.

PGXInventory: 2 módulos declarados y 1 dependencia de plugin habilitada en su descriptor. No es un orden de ejecución.

```mermaid
flowchart LR
  accTitle: Arquitectura de PGXInventory
  accDescr: PGXInventory: 2 módulos declarados y 1 dependencia de plugin habilitada en su descriptor. No es un orden de ejecución.
  P["PGXInventory"]
  M0["PGXInventoryRuntime"]
  P -->|Runtime| M0
  M1["PGXInventoryEditor"]
  P -->|Editor| M1
  D0["PGXCore"]
  P -. depende de .-> D0
```

[Abrir SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxinventory.svg) · [Fuente Mermaid](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxinventory.mmd).

Línea continua: módulo declarado y tipo Unreal. Línea discontinua: dependencia de otro plugin. No es un orden de ejecución.

| Módulo | Tipo | Fase del descriptor |
|---|---|---|
| `PGXInventoryRuntime` | Runtime | Default |
| `PGXInventoryEditor` | Editor | PostEngineInit |

Dependencias de plugin: `PGXCore`.

**Alcance de la candidata.** No incorpora persistencia, replicación ni equipamiento.

### Puntos de entrada

- `UPGXInventorySubsystem` — `Plugins/PGXInventory/Source/PGXInventoryRuntime/Public/PGXInventorySubsystem.h`
- `UPGXInventoryComponent` — `Plugins/PGXInventory/Source/PGXInventoryRuntime/Public/PGXInventoryComponent.h`
- `UPGXInventoryBlueprintLibrary` — `Plugins/PGXInventory/Source/PGXInventoryRuntime/Public/PGXInventoryBlueprintLibrary.h`

La documentación de la candidata no cambia la descarga publicada de v0.1.1.
<!-- /pgx-docs:guide-pgxinventory -->
