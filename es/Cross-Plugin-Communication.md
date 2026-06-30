# Comunicación Entre Plugins -- El Modelo de Tres Buses

## El Problema

PGX usa una topología estrella: cada plugin depende únicamente del L1 Core central, nunca
de otro plugin L2. Esto es esencial para la modularidad -- cualquier plugin puede añadirse o
quitarse sin romper a los demás.

Pero los sistemas necesitan comunicarse entre sí en runtime, sin excepción:

- La pantalla de carga necesita el progreso de compilación de shaders de PSO para mostrar una barra combinada.
- Audio necesita responder a cambios de estado del juego (silenciar durante pausa, hacer ducking durante
  diálogo, cambiar de música en la transición de nivel).
- Save necesita saber cuándo transiciona el game flow para poder disparar el auto-guardado.
- Las ceremonias de UI necesitan disparar señales de audio sin importar el módulo de audio.
- El gameplay dirigido por eventos (recoger objetos, disparadores de habilidad, respuestas de interacción) necesita
  un mecanismo de resolución que no codifique a fuego qué sistema responde.

En una arquitectura ingenua, esto se resuelve con dependencias directas. Audio importa
GameFlow. Save importa GameFlow. Loading importa PSO. En un mes, tienes una
telaraña de dependencias que convierte cada eliminación de plugin en un fallo de build en cascada.

PGX resuelve esto con tres buses de comunicación complementarios, todos viviendo en L1 Core
donde cualquier plugin puede alcanzarlos.

---

## Visión General de la Arquitectura

```
+-----------------------------------------------------------------------+
|                           L1 CORE                                     |
|                                                                       |
|  +-------------------+  +--------------------+  +------------------+  |
|  |   MESSAGE BUS     |  |   EVENT HANDLER    |  |  DATA REGISTRY   |  |
|  |   (notif. 1:N)    |  |   (ejecuta 1:1)    |  |  (almacena N:1)  |  |
|  |                   |  |                    |  |                  |  |
|  |  Canales pub/sub  |  |  Tag -> Handler    |  |  Tag -> Asset    |  |
|  |  Payloads tipados |  |  Dirigido por DT   |  |  Lookup O(1)     |  |
|  |  Buffer historial |  |  Gestion lifecycle |  |  Indice categoria|  |
|  |  Matching parcial |  |  Telemetria + bbox |  |  Carga asincrona |  |
|  +-------------------+  +--------------------+  +------------------+  |
|                                                                       |
+-----------------------------------------------------------------------+
         ^                         ^                        ^
         |                         |                        |
    +---------+  +---------+  +---------+  +---------+  +---------+
    |  Save   |  |  Audio  |  | Loading |  |   PSO   |  |GameFlow |
    +---------+  +---------+  +---------+  +---------+  +---------+
         Plugins L2 -- sin referencias directas entre si
```

Cada bus sirve un patrón de comunicación distinto. Usar el bus equivocado para una tarea dada
crea complejidad innecesaria. Usar el correcto mantiene todo limpio.

---

## Bus 1: Message Bus (Notificación 1:N)

### Cuándo Usarlo

Un sistema tiene información que cero o más sistemas pueden necesitar. El
emisor no sabe (ni le importa) quién está escuchando. Pub/sub clásico.

Ejemplos:
- "Acaba de empezar una transición de nivel" -- Loading, Audio y UI reaccionan cada uno de forma distinta.
- "La salud del jugador cambió a 30%" -- el HUD se actualiza, el audio reproduce el latido de poca vida,
  la cámara añade viñeta. El sistema de salud emite una sola vez; tres sistemas responden.
- "Los ajustes cambiaron" -- sliders de volumen, resolución, idioma. Múltiples sistemas aplican
  los nuevos valores de forma independiente.

### Cómo Funciona

```
Emisor                       Message Bus                    Oyentes
   |                            |                              |
   |  Broadcast(Channel, Data)  |                              |
   |--------------------------->|                              |
   |                            |  Channel: "PGX.Audio.Music"  |
   |                            |  Payload: {TrackTag, Fade}   |
   |                            |                              |
   |                            |----> Oyente A (Audio)        |
   |                            |----> Oyente B (UI)            |
   |                            |----> Oyente C (Analytics)    |
   |                            |                              |
   |                            |  (nadie en este canal?       |
   |                            |   el mensaje simplemente     |
   |                            |   se registra en el buffer)  |
```

Los **Canales** son GameplayTags. Cualquier tag en la jerarquía `PGX.Message.Channel.*`
(o cualquier tag personalizado) puede ser un canal. Esto significa que los canales son extensibles sin
cambios de código -- crea un nuevo tag, y tienes un nuevo canal.

Los **Payloads** son structs tipadas. El emisor difunde un tipo de struct específico, y los
oyentes declaran qué tipo esperan. La seguridad de tipos se aplica en el momento del registro, no en el
momento del broadcast -- un oyente registrado para el tipo de struct A no recibirá un
broadcast del tipo de struct B en el mismo canal.

El **Historial** es un buffer circular por canal. Los mensajes recientes se conservan para que
los paneles del inspector y las herramientas de debug puedan mostrar qué se difundió. El tamaño del buffer es
configurable por proyecto.

El **matching parcial de tags** es una función opcional. Un oyente registrado en
`PGX.Audio` con el matching parcial habilitado recibirá broadcasts en
`PGX.Audio.Music`, `PGX.Audio.SFX`, y cualquier otro tag hijo. Esto es útil para
monitorización agregada (p. ej., un inspector que vigila todos los eventos de audio).

### Integración con Blueprint

El message bus expone dos flujos de trabajo de Blueprint:

1. **Broadcast simple** -- un único nodo que envía un mensaje base con una referencia al
   emisor. Cubre el 90% de los casos de uso de Blueprint donde el receptor solo necesita
   saber "quién envió qué en qué canal".

2. **Oyente asíncrono tipado** -- un nodo latente que suspende el grafo de Blueprint hasta que
   llega un mensaje en el canal especificado. Los pines de salida incluyen el tag del
   canal, la referencia al emisor, y un pin de payload tipado que cambia de forma según el
   tipo de struct seleccionado. Cuando el tipo de struct se deja vacío, recibe todos los mensajes
   del canal sin importar el tipo de payload.

---

## Bus 2: Event Handler (Ejecución de Acción 1:1)

### Cuándo Usarlo

Un evento específico debe disparar un comportamiento específico, pero quieres configurar
*qué* comportamiento mediante datos en lugar de código. La distinción clave frente al message
bus: el llamante espera que se ejecute exactamente un handler, no un fan-out a N oyentes.

Ejemplos:
- "El jugador recogió el objeto X" -- resolver qué handler procesa esta recogida según
  la categoría del objeto (consumible, arma, objeto de misión). Handlers distintos, lógica distinta.
- "Disparador de auto-guardado" -- un único handler ejecuta la secuencia de guardado, comprobando
  posiblemente condiciones primero (¿está el jugador en una zona segura? ¿hay otro guardado en progreso?).
- "Ceremonia de UI: mostrar pantalla de victoria" -- un handler orquesta la secuencia de
  animación específica, la señal de audio, y el bloqueo de input para esta ceremonia.

### Cómo Funciona

```
+-------------------+     +------------------------+     +-------------------+
|   Codigo del Juego|     |    Event Handler Bus   |     |    Handler        |
|                   |     |                        |     |   (resuelto)      |
| Execute(EventTag, |---->|  1. Busca EventTag     |     |                   |
|   Context,        |     |     en filas de DT     |     |                   |
|   Payload)        |     |                        |     |                   |
|                   |     |  2. Encontrado? Resuelve|---->| CanExecute(Ctx)?  |
|                   |     |     la clase handler    |     |   |               |
|                   |     |                        |     |   +--si--> Execute(Ctx)
|                   |     |  3. Lifecycle:         |     |   |               |
|                   |     |     Singleton? reusa   |     |   +--no---> omite |
|                   |     |     Cached? check LRU  |     |                   |
|                   |     |     Ephemeral? nuevo   |     |                   |
|                   |     |                        |     |                   |
|                   |     |  4. Registra telemetria|     |                   |
|                   |     |  5. Dispara delegates  |     |                   |
+-------------------+     +------------------------+     +-------------------+
```

**Resolución dirigida por DataTable**: el mapeo de tag de evento a clase handler se
define en DataTables de UE5, no en código. Un diseñador puede añadir, quitar o intercambiar handlers
editando una tabla tipo hoja de cálculo en el editor. Sin recompilación necesaria.

Cada fila de DataTable contiene:

| Campo             | Propósito                                        |
|-------------------|------------------------------------------------|
| Event Tag         | El GameplayTag que dispara este handler      |
| Handler Class     | Qué clase instanciar (referencia suave)     |
| Lifecycle         | Singleton, Cached, o Ephemeral                 |
| Category Tag      | Agrupación para telemetría y seguimiento de presupuesto |
| Enabled           | Alternar sin eliminar la fila                  |
| Expected Payload  | Pista de tipo opcional para validación en el editor |

**Tres modos de lifecycle** controlan la gestión de instancias:

```
Singleton:    Una instancia para toda la sesion. Nunca se destruye.
              Usar para: gestores de estado global, servicios persistentes.

Cached:       Reusada entre llamadas, desalojada por LRU cuando la cache
              llega a su maximo configurado.
              Usar para: handlers que se disparan con frecuencia y tienen coste de setup.

Ephemeral:    Nueva instancia por ejecucion, destruida inmediatamente despues.
              Usar para: comportamientos de un solo disparo sin estado.
```

**Comprobación de condición**: los handlers pueden implementar una comprobación `CanExecute()` que se ejecuta
antes del `Execute()` principal. Esto habilita precondiciones dirigidas por datos -- "solo ejecutar
si el jugador no está en una pantalla de carga" o "solo ejecutar si no hay ningún guardado en
progreso". Los handlers de condición se resuelven a través del mismo sistema de tags.

**Despacho recursivo**: un handler puede llamar a `ExecuteSubHandler()` para disparar otro
handler desde dentro de su propia ejecución. Un límite de profundidad configurable (por defecto: 8)
previene cadenas infinitas.

**Telemetría y blackbox**: cada ejecución se registra -- tag, duración, éxito
o fallo, mensaje de error. Un buffer circular (tamaño configurable, por defecto 256) conserva
los registros más recientes para depuración. Las estadísticas por tag (número de ejecuciones, tiempo
medio, tasa de fallo) se rastrean continuamente.

### El Patrón Bridge

Los handlers integrados (auto-guardado, vaciado de config, ceremonias de audio) necesitan comunicarse
con sistemas L2. No pueden importar módulos L2 directamente -- eso violaría la topología
estrella. En su lugar, usan el message bus:

```
EventHandler resuelve el handler "AutoSave"
  |
  +-> Handler.Execute()
        |
        +-> BroadcastMessage("PGX.Message.System.AutoSave", payload)
              |
              +-> El oyente del sistema Save recoge el mensaje
                    |
                    +-> El sistema Save dispara la secuencia de auto-guardado
```

Este es el patrón "Message Bridge". El bus EventHandler resuelve *qué* hacer.
El message bus entrega la instrucción a *quién* lo hace. Ninguno de los dos buses conoce a
los consumidores del otro.

---

## Bus 3: Data Registry (Almacén de Datos Persistente)

### Cuándo Usarlo

Los sistemas necesitan descubrir, consultar y cargar assets que otros sistemas crearon. El
Registry no trata sobre eventos en runtime -- trata sobre encontrar y acceder a datos compartidos.

Ejemplos:
- Audio necesita encontrar definiciones de sonido registradas por el proyecto del juego.
- Save necesita descubrir qué clases de save game existen para cada contexto.
- Un sistema de armas necesita resolver definiciones de objetos por GameplayTag sin saber
  qué plugin las registró.
- Una herramienta del editor necesita listar todos los Data Assets de un tipo dado en todo el proyecto.

### Cómo Funciona

```
+-------------------+     +------------------------+     +-------------------+
|  Sistema A        |     |    Data Registry       |     |  Sistema B         |
|  (en init)        |     |                        |     |  (al consultar)   |
|                   |     |  Bases de datos:       |     |                   |
| CreateDatabase(   |---->|    "Weapons" [10 items] |<----| ResolveAsset(     |
|   "Weapons",      |     |    "Audio"  [47 items] |     |   "Weapons",      |
|   WeaponDefClass) |     |    "Save"   [ 3 items] |     |   "Sword.Fire")   |
|                   |     |                        |     |                   |
| RegisterAsset(    |---->|  Indice Primario:      |     | --> devuelve el   |
|   "Weapons",      |     |    ItemTag -> Entry     |     |    WeaponDef DA  |
|   SwordFireDA)    |     |    lookup O(1)          |     |    (cargado)      |
|                   |     |                        |     |                   |
|                   |     |  Indice de Categoria:  |     | FindByCategory(   |
|                   |     |    CategoryTag -> Items |<----| "Weapons",       |
|                   |     |    bucket lookup O(1)   |     |   "Swords")       |
+-------------------+     +------------------------+     +-------------------+
```

**Bases de datos tipadas**: cada base de datos se crea con una clase de asset esperada. El
registro valida que los assets registrados coincidan con el tipo esperado. No puedes
registrar accidentalmente una definición de audio en la base de datos de armas.

**Doble indexación**: el índice primario ofrece lookup O(1) por tag de item. El índice secundario
ofrece acceso O(1) por bucket de tag de categoría, seguido de un escaneo lineal dentro de la categoría.
Para una base de datos de 500 items en 20 categorías, una consulta de categoría toca ~25 items
en lugar de 500.

**Auto-descubrimiento**: cuando un sistema crea su base de datos, puede optar por un escaneo
automático del AssetRegistry. El registro encuentra todos los assets de la clase especificada,
extrae sus metadatos (tag, versión, nombre visible), y los registra sin
llamadas manuales.

**Carga perezosa**: el registro almacena referencias suaves por defecto. Ningún asset se carga
en memoria hasta que se solicita explícitamente. Hay tres patrones de acceso disponibles:

```
GetSoftReference()  --> Devuelve la ruta. Sin carga. Para mostrar en UI.
RequestLoad()       --> Carga asincrona con callback. Para gameplay.
ResolveAsset()      --> Carga sincrona. Para init o editor.
```

**Gestión de cache**: una vez cargado, un asset se cachea como referencia fuerte. La
cache se puede invalidar por base de datos para liberar memoria. La invalidación no
desregistra entradas -- el registro sigue conociendo los assets, pero necesitarían
cargarse de nuevo en el siguiente acceso.

**Autoría primero-en-DataTable (v2.0)**: para conjuntos de datos grandes (cientos de items), el
registro soporta un patrón de catálogo donde las entradas se definen en DataTables. Un
asset Registry Definition agrupa múltiples DataTables en una base de datos lógica con
políticas de resolución de conflictos (gana el primero, gana el último, o falla en conflicto).

---

## Cómo Trabajan Juntos los Tres Buses: Una Transición de Nivel

Aquí tienes un ejemplo concreto que muestra a los tres buses cooperando durante una transición
de nivel, una de las operaciones en runtime más complejas en un juego.

```
PASO 1: El codigo del juego solicita un cambio de nivel
        Game --> LevelFlow: "Ir a Level_Forest"

PASO 2: LevelFlow emite via MESSAGE BUS
        LevelFlow --> Message("PGX.LevelFlow.TransitionStarted", {TargetLevel})
             |
             +--> Oyente Loading: muestra la pantalla de carga
             +--> Oyente Audio: hace fade out de la musica actual, inicia ambiente de carga
             +--> Oyente Save: dispara auto-guardado de checkpoint

PASO 3: El auto-guardado de Save se dispara via EVENT HANDLER
        Save --> EventHandler: Execute("PGX.Event.AutoSave", context)
             |
             +--> El handler AutoSave se resuelve desde el DataTable
             +--> Handler.CanExecute() comprueba "no esta ya guardando"
             +--> Handler.Execute() emite Message("PGX.Message.System.AutoSave")
             +--> El oyente del sistema Save realiza el guardado real

PASO 4: La pantalla de carga consulta el DATA REGISTRY para la config visual
        Loading --> Registry: ResolveAsset("LoadingScreens", "Forest")
             |
             +--> Devuelve el Loading Profile DA para el nivel Forest
             +--> Loading aplica: imagen de fondo, consejos, estilo de barra de progreso

PASO 5: Empieza el precalentamiento de PSO, emite progreso via MESSAGE BUS
        PSO --> Message("PGX.PSO.Progress", {Compiled: 47, Total: 120})
             |
             +--> Oyente Loading: actualiza la barra de progreso combinada
                  (carga de nivel 60% + compilacion de shaders 39% = 50% combinado)

PASO 6: La carga del nivel termina, LevelFlow emite via MESSAGE BUS
        LevelFlow --> Message("PGX.LevelFlow.TransitionCompleted", {Level})
             |
             +--> Oyente Loading: inicia la secuencia de fade-out
             +--> Oyente Audio: cross-fade al ambiente y musica de Forest
             +--> Oyente GameFlow: actualiza los tags de estado
```

Observa:
- Ningún plugin L2 importa otro plugin L2.
- El message bus gestiona todo el fan-out 1:N (pasos 2, 5, 6).
- El event handler resuelve el comportamiento específico de auto-guardado (paso 3).
- El data registry proporciona la configuración de la pantalla de carga (paso 4).
- El handler del paso 3 usa el message bridge para alcanzar al sistema Save.

---

## Eligiendo el Bus Correcto

| Pregunta                                                  | Bus           |
|-----------------------------------------------------------|---------------|
| "Quiero notificar a quien le interese"                     | Message       |
| "Quiero que se ejecute exactamente un handler"             | EventHandler  |
| "Quiero encontrar y cargar un data asset por tag"           | Data Registry |
| "El destinatario debería ser configurable vía DataTable"   | EventHandler  |
| "Múltiples sistemas deberían reaccionar de forma independiente" | Message       |
| "Necesito lookup O(1) de datos persistentes"               | Data Registry |
| "Necesito telemetría sobre la frecuencia de una acción"     | EventHandler  |
| "Necesito emitir a canales que definiré más adelante"      | Message       |
| "Los diseñadores deberían controlar qué comportamiento se ejecuta, no los programadores" | EventHandler  |

---

## La Jerarquía de Tags como Namespace

Los tres buses usan GameplayTags para el direccionamiento. La jerarquía de tags actúa como un
namespace que previene colisiones y habilita el matching parcial:

```
PGX.Message.Channel.*       Canales del message bus (framework)
PGX.Message.System.*        Mensajes internos del framework
PGX.Event.*                 Disparadores del event handler
PGX.Event.Condition.*       Comprobaciones de precondicion
PGX.Event.Audio.*           Eventos de ceremonia de audio
PGX.Registry.Database.*     Identificadores de base de datos
PGX.Registry.Category.*     Agrupaciones de categoria
Game.Message.*              Canales de mensaje definidos por el usuario (convencion)
Game.Event.*                Tags de evento definidos por el usuario (convencion)
```

Los tags son extensibles sin cambios de código. Un diseñador añade una nueva fila a un archivo de datos
de GameplayTag, y queda disponible como canal, disparador de evento, o clave de
base de datos. El framework no necesita conocer de antemano los tags específicos del juego.

---

## Características de Rendimiento

| Operación                        | Bus           | Coste        |
|----------------------------------|---------------|-------------|
| Broadcast a N oyentes            | Message       | O(N)        |
| Registrar/desregistrar oyente    | Message       | O(1)        |
| Consulta de historial (últimos K mensajes) | Message       | O(K)        |
| Resolver handler por tag         | EventHandler  | O(1) hash   |
| Ejecutar handler                 | EventHandler  | O(1) + trabajo |
| Acierto de cache (Singleton/Cached) | EventHandler  | O(1)        |
| Buscar asset por tag             | Data Registry | O(1) hash   |
| Consulta de categoría             | Data Registry | O(bucket)   |
| Escaneo de auto-descubrimiento   | Data Registry | O(N assets) |

Ninguna de estas operaciones involucra reflexión, serialización, o llamadas de red. Son
operaciones en proceso, en memoria, aptas para el game thread.

---

## Conclusiones Clave

1. **Tres buses, tres patrones.** Message para notificación de fan-out. EventHandler
   para despacho de comportamiento dirigido por datos. Registry para búsqueda de assets persistentes. Cada uno tiene
   un propósito claro; mezclarlos crea acoplamiento innecesario.

2. **GameplayTags en todas partes.** Canales, disparadores de evento, claves de base de datos, y etiquetas
   de categoría son todos tags. Esto da extensibilidad sin cambios de código y matching
   parcial para monitorización agregada.

3. **El patrón bridge preserva la topología.** Los handlers integrados usan broadcasts de Message
   para alcanzar sistemas L2. El handler resuelve *qué* hacer; el mensaje lo entrega a
   *quién* lo hace. Sin imports L2-a-L2 en runtime.

4. **Resolución dirigida por datos.** Los mapeos de EventHandler viven en DataTables que los diseñadores
   editan. Añadir un nuevo evento de juego es un cambio de datos, no un cambio de código.

5. **Todo es observable.** El historial de Message, la telemetría de handlers, los registros de blackbox,
   y las estadísticas del registry -- los tres buses exponen diagnósticos a través de comandos de consola
   y paneles del inspector del editor.
