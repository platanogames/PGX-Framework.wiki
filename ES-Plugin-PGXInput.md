<!-- PGX-WIKI-ES/1 source=es/Plugin-PGXInput.md source-sha256=007944fc5dcab5833642a9499298c649e245471276e4b21ca8a42da7b959f8d0 body-sha256=971948aafeb82b58dbd629eaaf101e2070e66465357f00b618f6158bce642f6a -->
# PGXInput

Contextos de Enhanced Input, prioridades, exclusividad y búfer de entradas.

<!-- pgx-docs:guide-pgxinput -->
## Arquitectura del plugin

[English](Plugin-PGXInput) · [Todos los plugins](ES-Public-Plugin-Matrix).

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

[Abrir SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxinput.svg) · [Fuente Mermaid](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxinput.mmd).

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

La documentación de la candidata no cambia la descarga publicada de v0.1.1.
<!-- /pgx-docs:guide-pgxinput -->
