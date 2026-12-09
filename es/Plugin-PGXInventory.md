# PGXInventory

Añadir, retirar, apilar y transferir objetos con límites de peso y slots.

<!-- pgx-docs:guide-pgxinventory -->
## Arquitectura del plugin

[English](../Plugin-PGXInventory) · [Todos los plugins](Public-Plugin-Matrix).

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

[Abrir SVG](../diagrams/es/pgxinventory.svg) · [Fuente Mermaid](../diagrams/es/pgxinventory.mmd).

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

Guía de las fuentes de **PGX v0.2.0 Development Preview**. Consulta los archivos de la versión y los límites de validación de tu parche.
<!-- /pgx-docs:guide-pgxinventory -->
