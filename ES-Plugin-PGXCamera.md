<!-- PGX-WIKI-ES/1 source=es/Plugin-PGXCamera.md source-sha256=3d2a22bc473767fe4dae25685fe59a2eb905edf6371c7575152df4e6c302c725 body-sha256=a2b6e6141c7c4ebadf9c1feacf1cef261c1f62655e800fdbfa4d4448493499de -->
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

La documentación de la candidata no cambia la descarga publicada de v0.1.1.
<!-- /pgx-docs:guide-pgxcamera -->
