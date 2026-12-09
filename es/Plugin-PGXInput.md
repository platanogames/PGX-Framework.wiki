# PGXInput

Contextos de Enhanced Input, prioridades, exclusividad y búfer de entradas.

<!-- pgx-docs:guide-pgxinput -->
## Arquitectura del plugin

[English](../Plugin-PGXInput) · [Todos los plugins](Public-Plugin-Matrix).

Contextos de Enhanced Input, prioridades, exclusividad y búfer de entradas.

PGXInput: 2 módulos declarados y 2 dependencias de plugin habilitadas en su descriptor. No es un orden de ejecución.

```mermaid
flowchart LR
  accTitle: Arquitectura de PGXInput
  accDescr: PGXInput: 2 módulos declarados y 2 dependencias de plugin habilitadas en su descriptor. No es un orden de ejecución.
  P["PGXInput"]
  M0["PGXInputRuntime"]
  P -->|Runtime| M0
  M1["PGXInputEditor"]
  P -->|Editor| M1
  D0["PGXCore"]
  P -. depende de .-> D0
  D1["EnhancedInput"]
  P -. depende de .-> D1
```

[Abrir SVG](../diagrams/es/pgxinput.svg) · [Fuente Mermaid](../diagrams/es/pgxinput.mmd).

Línea continua: módulo declarado y tipo Unreal. Línea discontinua: dependencia de otro plugin. No es un orden de ejecución.

| Módulo | Tipo | Fase del descriptor |
|---|---|---|
| `PGXInputRuntime` | Runtime | Default |
| `PGXInputEditor` | Editor | Default |

Dependencias de plugin: `PGXCore`, `EnhancedInput`.

**Alcance de la candidata.** No ofrece reasignación de controles ni detección automática del dispositivo.

### Puntos de entrada

- `UPGXInputDeviceManager` — `Plugins/PGXInput/Source/PGXInputRuntime/Public/PGXInputDeviceManager.h`
- `UPGXInputSubsystem` — `Plugins/PGXInput/Source/PGXInputRuntime/Public/PGXInputSubsystem.h`
- `UPGXInputBlueprintLibrary` — `Plugins/PGXInput/Source/PGXInputRuntime/Public/PGXInputBlueprintLibrary.h`

Guía de las fuentes de **PGX v0.2.0 Development Preview**. Consulta los archivos de la versión y los límites de validación de tu parche.
<!-- /pgx-docs:guide-pgxinput -->
