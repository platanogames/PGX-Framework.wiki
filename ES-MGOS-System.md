<!-- PGX-WIKI-ES/1 source=es/MGOS-System.md source-sha256=369aafb5a10e53eb621a98360b6df4a524e47d63e4ad576483d593781ef38ae9 body-sha256=d3699b110b8d71eca9566320a804dada42a21f0d7e1ffc567db941c5b7f8d724 -->
# PGXMGOS

Observación de la recolección de basura, instantáneas y líneas base por clase.

<!-- pgx-docs:guide-pgxmgos -->
## Arquitectura del plugin

[English](MGOS-System) · [Todos los plugins](ES-Public-Plugin-Matrix).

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

[Abrir SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxmgos.svg) · [Fuente Mermaid](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxmgos.mmd).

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

La documentación de la candidata no cambia la descarga publicada de v0.1.1.
<!-- /pgx-docs:guide-pgxmgos -->
