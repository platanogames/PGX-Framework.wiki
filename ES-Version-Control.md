<!-- PGX-WIKI-ES/1 source=es/Version-Control.md source-sha256=e2822fd6e23b897b2ed32ff92226e765795ebdec425f5373a1bbb6ac3e59e4f2 body-sha256=bd2a479b43a7f64b989bdbc748a32101a0b9905fc8f90a8c91c76375d80ed7ad -->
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

La documentación de la candidata no cambia la descarga publicada de v0.1.1.
<!-- /pgx-docs:guide-pgxversioncontrol -->
