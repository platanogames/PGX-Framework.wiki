# PGXMGOS

Observación de la recolección de basura, instantáneas y líneas base por clase.

<!-- pgx-docs:guide-pgxmgos -->
## Arquitectura del plugin

[English](../MGOS-System) · [Todos los plugins](Public-Plugin-Matrix).

Observación de la recolección de basura, instantáneas y líneas base por clase.

PGXMGOS: 2 módulos declarados y 1 dependencia de plugin habilitada en su descriptor. No es un orden de ejecución.

```mermaid
flowchart LR
  accTitle: Arquitectura de PGXMGOS
  accDescr: PGXMGOS: 2 módulos declarados y 1 dependencia de plugin habilitada en su descriptor. No es un orden de ejecución.
  P["PGXMGOS"]
  M0["PGXMGOSRuntime"]
  P -->|Runtime| M0
  M1["PGXMGOSEditor"]
  P -->|Editor| M1
  D0["PGXCore"]
  P -. depende de .-> D0
```

[Abrir SVG](../diagrams/es/pgxmgos.svg) · [Fuente Mermaid](../diagrams/es/pgxmgos.mmd).

Línea continua: módulo declarado y tipo Unreal. Línea discontinua: dependencia de otro plugin. No es un orden de ejecución.

| Módulo | Tipo | Fase del descriptor |
|---|---|---|
| `PGXMGOSRuntime` | Runtime | Default |
| `PGXMGOSEditor` | Editor | Default |

Dependencias de plugin: `PGXCore`.

**Alcance de la candidata.** No sustituye al perfilado del motor.

### Puntos de entrada

- `UPGXGCObserverSubsystem` — `Plugins/PGXMGOS/Source/PGXMGOSRuntime/Public/PGXGCObserverSubsystem.h`
- `UPGXMGOSBlueprintLibrary` — `Plugins/PGXMGOS/Source/PGXMGOSRuntime/Public/PGXMGOSBlueprintLibrary.h`
- `UPGXMGOSTestUtility` — `Plugins/PGXMGOS/Source/PGXMGOSRuntime/Public/PGXMGOSTestUtility.h`

Guía de las fuentes de **PGX v0.2.0 Development Preview**. Consulta los archivos de la versión y los límites de validación de tu parche.
<!-- /pgx-docs:guide-pgxmgos -->
