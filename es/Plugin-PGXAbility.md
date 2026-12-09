# PGXAbility

Fachadas experimentales para habilidades, atributos y efectos del Gameplay Ability System.

<!-- pgx-docs:guide-pgxability -->
## Arquitectura del plugin

[English](../Plugin-PGXAbility) · [Todos los plugins](Public-Plugin-Matrix).

Fachadas experimentales para habilidades, atributos y efectos del Gameplay Ability System.

PGXAbility: 2 módulos declarados y 2 dependencias de plugin habilitadas en su descriptor. No es un orden de ejecución.

```mermaid
flowchart LR
  accTitle: Arquitectura de PGXAbility
  accDescr: PGXAbility: 2 módulos declarados y 2 dependencias de plugin habilitadas en su descriptor. No es un orden de ejecución.
  P["PGXAbility"]
  M0["PGXAbilityRuntime"]
  P -->|Runtime| M0
  M1["PGXAbilityEditor"]
  P -->|Editor| M1
  D0["PGXCore"]
  P -. depende de .-> D0
  D1["GameplayAbilities"]
  P -. depende de .-> D1
```

[Abrir SVG](../diagrams/es/pgxability.svg) · [Fuente Mermaid](../diagrams/es/pgxability.mmd).

Línea continua: módulo declarado y tipo Unreal. Línea discontinua: dependencia de otro plugin. No es un orden de ejecución.

| Módulo | Tipo | Fase del descriptor |
|---|---|---|
| `PGXAbilityRuntime` | Runtime | Default |
| `PGXAbilityEditor` | Editor | Default |

Dependencias de plugin: `PGXCore`, `GameplayAbilities`.

**Alcance de la candidata.** El proyecto configura ActorInfo y la replicación.

### Puntos de entrada

- `UPGXAbilitySubsystem` — `Plugins/PGXAbility/Source/PGXAbilityRuntime/Public/PGXAbilitySubsystem.h`
- `UPGXAbilityComponent` — `Plugins/PGXAbility/Source/PGXAbilityRuntime/Public/PGXAbilityComponent.h`
- `UPGXAbilityBlueprintLibrary` — `Plugins/PGXAbility/Source/PGXAbilityRuntime/Public/PGXAbilityBlueprintLibrary.h`

Guía de las fuentes de **PGX v0.2.0 Development Preview**. Consulta los archivos de la versión y los límites de validación de tu parche.
<!-- /pgx-docs:guide-pgxability -->
