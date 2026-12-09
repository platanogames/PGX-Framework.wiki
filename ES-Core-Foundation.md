<!-- PGX-WIKI-ES/1 source=es/Core-Foundation.md source-sha256=20b9e52b35485d1af7f67e64308d4fad24bfc00df561e66be02e7284ae180faa body-sha256=984b6b040a7ad625367fe61487145241423dc7e24fe7984a2d0d3758245156f7 -->
# PGXCore

Contratos compartidos: configuración, registro, mensajes, manejadores de eventos y observabilidad.

<!-- pgx-docs:guide-pgxcore -->
## Arquitectura del plugin

[English](Core-Foundation) · [Todos los plugins](ES-Public-Plugin-Matrix).

Contratos compartidos: configuración, registro, mensajes, manejadores de eventos y observabilidad.

PGXCore: 5 módulos declarados y 1 dependencia de plugin habilitada en su descriptor. No es un orden de ejecución.

```mermaid
flowchart LR
  accTitle: Arquitectura de PGXCore
  accDescr: PGXCore: 5 módulos declarados y 1 dependencia de plugin habilitada en su descriptor. No es un orden de ejecución.
  P["PGXCore"]
  M0["PGXCoreRuntime"]
  P -->|Runtime| M0
  M1["PGXCoreEditor"]
  P -->|Editor| M1
  M2["PGXCoreNodes"]
  P -->|UncookedOnly| M2
  M3["PGXCoreDeveloper"]
  P -->|DeveloperTool| M3
  M4["PGXRegistryEditor"]
  P -->|Editor| M4
  D0["SlateIM"]
  P -. depende de .-> D0
```

[Abrir SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxcore.svg) · [Fuente Mermaid](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxcore.mmd).

Línea continua: módulo declarado y tipo Unreal. Línea discontinua: dependencia de otro plugin. No es un orden de ejecución.

| Módulo | Tipo | Fase del descriptor |
|---|---|---|
| `PGXCoreRuntime` | Runtime | Default |
| `PGXCoreEditor` | Editor | Default |
| `PGXCoreNodes` | UncookedOnly | Default |
| `PGXCoreDeveloper` | DeveloperTool | Default |
| `PGXRegistryEditor` | Editor | Default |

Dependencias de plugin: `SlateIM`.

**Alcance de la candidata.** Es la base del conjunto público; un contrato compartido no es una mecánica de juego.

### Puntos de entrada

- `UPGXAPIManager` — `Plugins/PGXCore/Source/PGXCoreRuntime/Public/Subsystems/PGXAPIManager.h`
- `UPGXConfigSubsystem` — `Plugins/PGXCore/Source/PGXCoreRuntime/Public/Subsystems/PGXConfigSubsystem.h`
- `UPGXCoreTaggedRegistrySubsystem` — `Plugins/PGXCore/Source/PGXCoreRuntime/Public/Subsystems/PGXCoreTaggedRegistrySubsystem.h`

### Demo: ¿cuándo cuenta una interacción?

La demo elige el próximo número; GameFlow valida el estado y Save persiste los datos. Solo se confirma el contador si guardar devuelve éxito. Ante un error se restaura el valor previo y, cuando procede, se solicita volver al estado anterior.

```mermaid
flowchart TD
  accTitle: Demo: ¿cuándo cuenta una interacción?
  accDescr: La demo elige el próximo número; GameFlow valida el estado y Save persiste los datos. Solo se confirma el contador si guardar devuelve éxito. Ante un error se restaura el valor previo y, cuando procede, se solicita volver al estado anterior.
  A["La demo recibe la interacción"] --> B["Calcula el próximo contador"]
  B --> C{"¿GameFlow acepta el cambio de estado?"}
  C -->|No| F["Termina sin escribir el nuevo valor"]
  C -->|Sí| D["Escribe el valor provisional en el dominio"]
  D --> E{"¿SaveContext devuelve éxito?"}
  E -->|Sí| G["Confirma el nuevo contador"]
  E -->|No| H["Restaura el valor anterior en memoria"]
  H --> I["Si procede, solicita volver al estado anterior"]
```

[Abrir SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/demo-contador.svg) · [Fuente Mermaid](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/demo-contador.mmd).

Guía de las fuentes de **PGX v0.2.0 Development Preview**. Consulta los archivos de la versión y los límites de validación de tu parche.
<!-- /pgx-docs:guide-pgxcore -->
