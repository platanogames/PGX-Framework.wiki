# PGXCamera

Gestión del modo de cámara y su configuración.

<!-- pgx-docs:guide-pgxcamera -->
## Arquitectura del plugin

[English](../Plugin-PGXCamera) · [Todos los plugins](Public-Plugin-Matrix).

Gestión del modo de cámara y su configuración.

PGXCamera: 2 módulos declarados y 1 dependencia de plugin habilitada en su descriptor. No es un orden de ejecución.

```mermaid
flowchart LR
  accTitle: Arquitectura de PGXCamera
  accDescr: PGXCamera: 2 módulos declarados y 1 dependencia de plugin habilitada en su descriptor. No es un orden de ejecución.
  P["PGXCamera"]
  M0["PGXCameraRuntime"]
  P -->|Runtime| M0
  M1["PGXCameraEditor"]
  P -->|Editor| M1
  D0["PGXCore"]
  P -. depende de .-> D0
```

[Abrir SVG](../diagrams/es/pgxcamera.svg) · [Fuente Mermaid](../diagrams/es/pgxcamera.mmd).

Línea continua: módulo declarado y tipo Unreal. Línea discontinua: dependencia de otro plugin. No es un orden de ejecución.

| Módulo | Tipo | Fase del descriptor |
|---|---|---|
| `PGXCameraRuntime` | Runtime | Default |
| `PGXCameraEditor` | Editor | PostEngineInit |

Dependencias de plugin: `PGXCore`.

**Alcance de la candidata.** No hace mezclas de cámaras, modificadores ni resolución de colisiones.

### Puntos de entrada

- `UPGXCameraSubsystem` — `Plugins/PGXCamera/Source/PGXCameraRuntime/Public/PGXCameraSubsystem.h`
- `UPGXCameraComponent` — `Plugins/PGXCamera/Source/PGXCameraRuntime/Public/PGXCameraComponent.h`

Guía de las fuentes de **PGX v0.2.0 Development Preview**. Consulta los archivos de la versión y los límites de validación de tu parche.
<!-- /pgx-docs:guide-pgxcamera -->
