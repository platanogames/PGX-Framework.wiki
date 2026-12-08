# PGXAI

Registro de agentes de juego y ejecución y consulta de Behavior Trees.

<!-- pgx-docs:guide-pgxai -->
## Arquitectura del plugin

[English](../Plugin-PGXAI) · [Todos los plugins](Public-Plugin-Matrix).

Registro de agentes de juego y ejecución y consulta de Behavior Trees.

PGXAI: 2 módulos declarados y 1 dependencias de plugin habilitadas en su descriptor. No es un orden de ejecución.

```mermaid
flowchart LR
  accTitle: Arquitectura de PGXAI
  accDescr: PGXAI: 2 módulos declarados y 1 dependencias de plugin habilitadas en su descriptor. No es un orden de ejecución.
  P["PGXAI"]
  M0["PGXAIRuntime"]
  P -->|Runtime| M0
  M1["PGXAIEditor"]
  P -->|Editor| M1
  D0["PGXCore"]
  P -. depende de .-> D0
```

[Abrir SVG](../diagrams/es/pgxai.svg) · [Fuente Mermaid](../diagrams/es/pgxai.mmd).

Línea continua: módulo declarado y tipo Unreal. Línea discontinua: dependencia de otro plugin. No es un orden de ejecución.

| Módulo | Tipo | Fase del descriptor |
|---|---|---|
| `PGXAIRuntime` | Runtime | Default |
| `PGXAIEditor` | Editor | Default |

Dependencias de plugin: `PGXCore`.

**Alcance de la candidata.** No es el asistente de programación. Percepción, planificación y coordinación de escuadras no están completas.

### Puntos de entrada

- `UPGXAISubsystem` — `Plugins/PGXAI/Source/PGXAIRuntime/Public/PGXAISubsystem.h`
- `UPGXPerceptionComponent` — `Plugins/PGXAI/Source/PGXAIRuntime/Public/PGXPerceptionComponent.h`
- `UPGXAIBlueprintLibrary` — `Plugins/PGXAI/Source/PGXAIRuntime/Public/PGXAIBlueprintLibrary.h`

La documentación de la candidata no cambia la descarga publicada de v0.1.1.
<!-- /pgx-docs:guide-pgxai -->
