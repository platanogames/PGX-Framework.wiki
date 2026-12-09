<!-- PGX-WIKI-ES/1 source=es/Plugin-PGXAbility.md source-sha256=372d1cdd6a712b54e7e26ebc710a94de738c77fa06490f622552095993038305 body-sha256=b7b7ace8ff50f7f14e1547bf74f83f6d71d4619dc1f8a2577cf245c81fca0753 -->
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

Guía de las fuentes de **PGX v0.2.0 Development Preview**. Consulta los archivos de la versión y los límites de validación de tu parche.
<!-- /pgx-docs:guide-pgxability -->
