<!-- PGX-WIKI-ES/1 source=es/Plugin-PGXAbility.md source-sha256=3173699040ce45e041bbf24ba925d9ed295aa3fb8491c3867b25a7ad7f10f974 body-sha256=85d27a800552e0c81a8b43a3d925f6fcdf59e2741b7d06a0d9f28ca1e85eeaaa -->
# PGXAbility

Fachadas experimentales para habilidades, atributos y efectos del Gameplay Ability System.

<!-- pgx-docs:guide-pgxability -->
## Arquitectura del plugin

[English](Plugin-PGXAbility) · [Todos los plugins](ES-Public-Plugin-Matrix).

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

[Abrir SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxability.svg) · [Fuente Mermaid](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxability.mmd).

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

La documentación de la candidata no cambia la descarga publicada de v0.1.1.
<!-- /pgx-docs:guide-pgxability -->
