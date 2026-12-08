# PGXPSO

Precalentamiento de PSO por contexto, lotes y eliminación de duplicados.

<!-- pgx-docs:guide-pgxpso -->
## Arquitectura del plugin

[English](../PSO-System) · [Todos los plugins](Public-Plugin-Matrix).

Precalentamiento de PSO por contexto, lotes y eliminación de duplicados.

PGXPSO: 2 módulos declarados y 1 dependencias de plugin habilitadas en su descriptor. No es un orden de ejecución.

```mermaid
flowchart LR
  accTitle: Arquitectura de PGXPSO
  accDescr: PGXPSO: 2 módulos declarados y 1 dependencias de plugin habilitadas en su descriptor. No es un orden de ejecución.
  P["PGXPSO"]
  M0["PGXPSORuntime"]
  P -->|Runtime| M0
  M1["PGXPSOEditor"]
  P -->|Editor| M1
  D0["PGXCore"]
  P -. depende de .-> D0
```

[Abrir SVG](../diagrams/es/pgxpso.svg) · [Fuente Mermaid](../diagrams/es/pgxpso.mmd).

Línea continua: módulo declarado y tipo Unreal. Línea discontinua: dependencia de otro plugin. No es un orden de ejecución.

| Módulo | Tipo | Fase del descriptor |
|---|---|---|
| `PGXPSORuntime` | Runtime | Default |
| `PGXPSOEditor` | Editor | Default |

Dependencias de plugin: `PGXCore`.

**Alcance de la candidata.** Hay que validar los pipelines en cada plataforma del proyecto.

### Puntos de entrada

- `UPGXPSOSubsystem` — `Plugins/PGXPSO/Source/PGXPSORuntime/Public/PGXPSOSubsystem.h`
- `UPGXPSOBlueprintLibrary` — `Plugins/PGXPSO/Source/PGXPSORuntime/Public/PGXPSOBlueprintLibrary.h`
- `UPGXPSOTestUtility` — `Plugins/PGXPSO/Source/PGXPSORuntime/Public/PGXPSOTestUtility.h`

La documentación de la candidata no cambia la descarga publicada de v0.1.1.
<!-- /pgx-docs:guide-pgxpso -->
