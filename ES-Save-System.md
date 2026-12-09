<!-- PGX-WIKI-ES/1 source=es/Save-System.md source-sha256=a44932c37540d2b174607e1ace103bb10e02896b2b00dc3439686c4033d9e71d body-sha256=c179dcdfbf60e057f39021b07c829d70f199b3a1fb62b53313806183a188e326 -->
# PGXSave

Slots y dominios de guardado, serialización, copias de seguridad y proveedores de almacenamiento.

<!-- pgx-docs:guide-pgxsave -->
## Arquitectura del plugin

[English](Save-System) · [Todos los plugins](ES-Public-Plugin-Matrix).

Slots y dominios de guardado, serialización, copias de seguridad y proveedores de almacenamiento.

PGXSave: 2 módulos declarados y 1 dependencia de plugin habilitada en su descriptor. No es un orden de ejecución.

```mermaid
flowchart LR
  accTitle: Arquitectura de PGXSave
  accDescr: PGXSave: 2 módulos declarados y 1 dependencia de plugin habilitada en su descriptor. No es un orden de ejecución.
  P["PGXSave"]
  M0["PGXSaveRuntime"]
  P -->|Runtime| M0
  M1["PGXSaveNodes"]
  P -->|UncookedOnly| M1
  D0["PGXCore"]
  P -. depende de .-> D0
```

[Abrir SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxsave.svg) · [Fuente Mermaid](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxsave.mmd).

Línea continua: módulo declarado y tipo Unreal. Línea discontinua: dependencia de otro plugin. No es un orden de ejecución.

| Módulo | Tipo | Fase del descriptor |
|---|---|---|
| `PGXSaveRuntime` | Runtime | Default |
| `PGXSaveNodes` | UncookedOnly | Default |

Dependencias de plugin: `PGXCore`.

**Alcance de la candidata.** La compatibilidad entre versiones de los datos del juego sigue siendo responsabilidad del proyecto.

### Puntos de entrada

- `UPGXSaveSubsystem` — `Plugins/PGXSave/Source/PGXSaveRuntime/Public/PGXSaveSubsystem.h`
- `UPGXSaveBlueprintLibrary` — `Plugins/PGXSave/Source/PGXSaveRuntime/Public/PGXSaveBlueprintLibrary.h`
- `UPGXSaveTestUtility` — `Plugins/PGXSave/Source/PGXSaveRuntime/Public/PGXSaveTestUtility.h`

### PGX Save: escribir un valor no es guardar la partida

La demo cambia un dato del dominio en memoria. Una operación explícita de contexto y slot pide a PGXSave que lo guarde mediante su proveedor. Tras reabrir, solo se lee el contador si se cargó la partida y hay un dominio válido.

```mermaid
sequenceDiagram
  accTitle: PGX Save: escribir un valor no es guardar la partida
  accDescr: La demo cambia un dato del dominio en memoria. Una operación explícita de contexto y slot pide a PGXSave que lo guarde mediante su proveedor. Tras reabrir, solo se lee el contador si se cargó la partida y hay un dominio válido.
  participant J as Demo
  participant D as Dominio en memoria
  participant S as PGXSave
  participant P as Proveedor
  J->>D: WriteInt · valor provisional
  J->>S: SaveContext · contexto y slot
  S->>P: SaveBytes
  S-->>J: Resultado del guardado
  Note over J,P: Al reabrir con un slot existente
  J->>S: LoadContext
  S->>P: LoadBytes
  alt Carga y dominio válidos
    J->>D: ReadInt · recuperar contador
  else No se puede recuperar
    Note over J,S: La demo sale sin sobrescribir la partida
  end
```

[Abrir SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/save-memoria-persistencia.svg) · [Fuente Mermaid](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/save-memoria-persistencia.mmd).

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
<!-- /pgx-docs:guide-pgxsave -->
