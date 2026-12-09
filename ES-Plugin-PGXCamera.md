<!-- PGX-WIKI-ES/1 source=es/Plugin-PGXCamera.md source-sha256=c89b3e4fb5e78369db7b09e20427ac1c46ef0c689482a857fcb0087f2704943d body-sha256=91ef5501f0c0565b54a390e03888d8ecf4bd128e9472010042325861f4fa35ba -->
# PGXCamera

Gestión del modo de cámara y su configuración.

<!-- pgx-docs:guide-pgxcamera -->
## Arquitectura del plugin

[English](Plugin-PGXCamera) · [Todos los plugins](ES-Public-Plugin-Matrix).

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

[Abrir SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxcamera.svg) · [Fuente Mermaid](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxcamera.mmd).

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
