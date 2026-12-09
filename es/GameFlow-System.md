# PGXGameFlow

Estados por canal y Gameplay Tag, reglas de transición e historial.

<!-- pgx-docs:guide-pgxgameflow -->
## Arquitectura del plugin

[English](../GameFlow-System) · [Todos los plugins](Public-Plugin-Matrix).

Estados por canal y Gameplay Tag, reglas de transición e historial.

PGXGameFlow: 2 módulos declarados y 1 dependencia de plugin habilitada en su descriptor. No es un orden de ejecución.

```mermaid
flowchart LR
  accTitle: Arquitectura de PGXGameFlow
  accDescr: PGXGameFlow: 2 módulos declarados y 1 dependencia de plugin habilitada en su descriptor. No es un orden de ejecución.
  P["PGXGameFlow"]
  M0["PGXGameFlowRuntime"]
  P -->|Runtime| M0
  M1["PGXGameFlowEditor"]
  P -->|Editor| M1
  D0["PGXCore"]
  P -. depende de .-> D0
```

[Abrir SVG](../diagrams/es/pgxgameflow.svg) · [Fuente Mermaid](../diagrams/es/pgxgameflow.mmd).

Línea continua: módulo declarado y tipo Unreal. Línea discontinua: dependencia de otro plugin. No es un orden de ejecución.

| Módulo | Tipo | Fase del descriptor |
|---|---|---|
| `PGXGameFlowRuntime` | Runtime | Default |
| `PGXGameFlowEditor` | Editor | Default |

Dependencias de plugin: `PGXCore`.

**Alcance de la candidata.** Las API pueden cambiar durante la versión preliminar; el filtro de reglas y la aceptación final no son la misma cosa.

Si no hay regla para el estado de origen exacto, **pasa el filtro de reglas**. Una lista configurada y los vetos pueden restringir el destino; siguen vigentes las comprobaciones del canal, redundancia y cola.

### Puntos de entrada

- `UPGXGameFlowSubsystem` — `Plugins/PGXGameFlow/Source/PGXGameFlowRuntime/Public/PGXGameFlowSubsystem.h`
- `UPGXLevelTransitionSubsystem` — `Plugins/PGXGameFlow/Source/PGXGameFlowRuntime/Public/PGXLevelTransitionSubsystem.h`
- `UPGXSessionManager` — `Plugins/PGXGameFlow/Source/PGXGameFlowRuntime/Public/PGXSessionManager.h`

### GameFlow: ¿la regla deja pasar el destino?

Se comprueba la regla del estado de origen. Sin regla, este filtro permite; una lista activa o un veto pueden rechazar. Pasar este filtro no garantiza aplicar el cambio.

```mermaid
flowchart TD
  accTitle: GameFlow: ¿la regla deja pasar el destino?
  accDescr: Se comprueba la regla del estado de origen. Sin regla, este filtro permite; una lista activa o un veto pueden rechazar. Pasar este filtro no garantiza aplicar el cambio.
  A["Estado de origen y destino"] --> B{"¿Hay regla para ese origen?"}
  B -->|No| OK["Pasa el filtro de reglas"]
  B -->|Sí| C{"¿Lista de permitidos vacía o destino en una rama permitida?"}
  C -->|No| NO["Rechazo de la transición"]
  C -->|Sí| D{"¿Algún veto coincide con el destino?"}
  D -->|Sí| NO
  D -->|No| OK
```

[Abrir SVG](../diagrams/es/gameflow-reglas.svg) · [Fuente Mermaid](../diagrams/es/gameflow-reglas.mmd).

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

[Abrir SVG](../diagrams/es/demo-contador.svg) · [Fuente Mermaid](../diagrams/es/demo-contador.mmd).

Guía de las fuentes de **PGX v0.2.0 Development Preview**. Consulta los archivos de la versión y los límites de validación de tu parche.
<!-- /pgx-docs:guide-pgxgameflow -->
