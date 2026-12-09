<!-- PGX-WIKI-ES/1 source=es/Version-Control.md source-sha256=0a242e2fe5039a439dc7a886c28ccfd8db1067da8818e87a53e1c1a827a526d1 body-sha256=52d2f273e9a4ee50c494928147565c4e0f550a88f7fa95e920d5d8d6644423a5 -->
# PGXVersionControl

Changelists, validaciones e inspección sobre el control de versiones de Unreal.

<!-- pgx-docs:guide-pgxversioncontrol -->
## Arquitectura del plugin

[English](Version-Control) · [Todos los plugins](ES-Public-Plugin-Matrix).

Changelists, validaciones e inspección sobre el control de versiones de Unreal.

PGXVersionControl: 1 módulo declarado y 1 dependencia de plugin habilitada en su descriptor. No es un orden de ejecución.

```mermaid
flowchart LR
  accTitle: Arquitectura de PGXVersionControl
  accDescr: PGXVersionControl: 1 módulo declarado y 1 dependencia de plugin habilitada en su descriptor. No es un orden de ejecución.
  P["PGXVersionControl"]
  M0["PGXVersionControlEditor"]
  P -->|Editor| M0
  D0["PGXCore"]
  P -. depende de .-> D0
```

[Abrir SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxversioncontrol.svg) · [Fuente Mermaid](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxversioncontrol.mmd).

Línea continua: módulo declarado y tipo Unreal. Línea discontinua: dependencia de otro plugin. No es un orden de ejecución.

| Módulo | Tipo | Fase del descriptor |
|---|---|---|
| `PGXVersionControlEditor` | Editor | Default |

Dependencias de plugin: `PGXCore`.

**Alcance de la candidata.** El comportamiento depende del proveedor activo de Unreal.

### Puntos de entrada

- `UPGXSourceControlSubsystem` — `Plugins/PGXVersionControl/Source/PGXVersionControlEditor/Public/PGXSourceControlSubsystem.h`
- `UPGXVersionControlSettings` — `Plugins/PGXVersionControl/Source/PGXVersionControlEditor/Public/PGXVersionControlSettings.h`

Guía de las fuentes de **PGX v0.2.0 Development Preview**. Consulta los archivos de la versión y los límites de validación de tu parche.
<!-- /pgx-docs:guide-pgxversioncontrol -->
