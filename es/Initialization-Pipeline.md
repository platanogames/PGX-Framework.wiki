# Pipeline de Inicialización -- Secuencia de Arranque Determinista

## El Problema

En un proyecto típico de Unreal Engine 5 con diez o más subsistemas interconectados,
el orden de arranque es en la práctica indefinido. El motor crea objetos
`UGameInstanceSubsystem` en un orden determinado por la secuencia de carga de módulos,
que a su vez varía entre builds de editor, standalone y cooked. Cuando el Sistema A
consulta al Sistema B durante su propio `Initialize()`, pero B aún no se ha inicializado,
obtienes uno de tres resultados:

1. **Crash duro** -- dereferencia de puntero nulo sobre un subsistema que aún no existe.
2. **Estado erróneo silencioso** -- la consulta devuelve datos por defecto/vacíos, y el
   sistema que llama continúa con suposiciones incorrectas que solo se manifiestan
   minutos después.
3. **Condición de carrera** -- funciona en el editor, falla en distribución, porque el
   orden de carga de módulos cambió entre configuraciones.

Ninguno de estos es aceptable. Un framework que se distribuye a producción necesita una
secuencia de arranque determinista, repetible y documentada.

---

## La Solución de PGX

PGX impone una cadena de inicialización fija en todos sus subsistemas:

```
Profile --> GameFlow --> Log --> Save --> PSO --> Widget --> Audio --> Registry --> Message --> EventHandler
   [1]        [2]       [3]     [4]     [5]      [6]      [7]       [8]         [9]         [10]
```

Cada subsistema declara a su predecesor como una dependencia de inicialización explícita
usando el mecanismo `InitializeDependency<T>()` integrado del motor. Esto significa:

- El propio motor garantiza el orden. No hace falta un init manager personalizado.
- Si falta una dependencia (plugin deshabilitado), el motor lo reporta en el arranque.
- La cadena es visible en el código y se aplica en tiempo de compilación.

---

## Por qué Este Orden Específico

El orden no es arbitrario. Cada eslabón de la cadena tiene una justificación técnica
concreta.

### 1. Profile (Primero)

Profile es el "tribunal constitucional" del framework. Resuelve las capacidades de
plataforma, los presupuestos de recursos y las políticas de características desde un
modelo de configuración por capas. Cada otro sistema consulta a Profile durante su
propia inicialización para determinar sus restricciones operativas.

Ejemplo: Audio le pregunta a Profile si la plataforma actual soporta HRTF. Si Profile
aún no se ha resuelto, Audio no puede configurar su backend espacial.

### 2. GameFlow (Después de Profile)

GameFlow provee el contexto de estado a nivel de aplicación usando canales de
GameplayTag. Sistemas como Loading, PSO y Audio se registran para notificaciones de
cambio de estado durante su propia init. GameFlow debe estar listo para aceptar esos
registros.

### 3. Log (Después de GameFlow)

El sistema de logging polimórfico lee los límites de verbosidad y las políticas de
enrutado de salida desde el Profile resuelto. También observa el estado de GameFlow para
ajustar la severidad del log durante transiciones críticas (p. ej., suprimir salida
verbosa durante las cargas de nivel).

### 4. Save (Después de Log)

El sistema de persistencia necesita a Profile para conocer sus políticas de
almacenamiento (modo de guardado, flags de cifrado, compresión). Necesita a Log operativo
para reportar los resultados del descubrimiento de slots. No depende de GameFlow
directamente, pero el orden de la cadena garantiza que GameFlow esté listo.

### 5. PSO (Después de Save)

El precalentamiento de Pipeline State Objects lee sus manifests de precaché de shaders
desde assets de configuración. También consulta el estado de GameFlow para decidir si
empezar la compilación inmediatamente o diferirla. El progreso de PSO lo consume después
el sistema de Loading.

### 6. Widget (Después de PSO)

La capa de overlay de UI necesita los datos de progreso de PSO disponibles para mostrar.
También consulta a Profile para determinar el escalado de resolución y los límites de
presupuesto de widgets.

### 7. Audio (Después de Widget)

Audio inicializa dos subsistemas (uno persistente por sesión y uno por nivel). Lee los
rasgos de plataforma desde Profile, se registra para los cambios de estado de GameFlow y
configura la integración con Save para las preferencias de volumen del usuario. Todos
esos sistemas deben estar listos.

### 8. Registry (Después de Audio)

El data registry central realiza un escaneo del AssetRegistry para indexar todos los Data
Assets del framework. Para este punto, todos los sistemas que registran sus propios assets
(slots de Save, definiciones de Audio, configs de PSO) ya lo han hecho.

### 9. Message (Después de Registry)

El message bus pub/sub. Se inicializa tarde porque los sistemas de init temprana se
comunican mediante bindings de delegate directos. Message es la infraestructura para la
comunicación entre plugins en runtime, no para el bootstrap.

### 10. EventHandler (Después de Message)

El bus de resolución de comportamiento data-driven depende de Message porque sus handlers
integrados se comunican con otros sistemas exclusivamente mediante broadcasts de mensajes.
EventHandler es el último eslabón porque es el más "runtime" de los sistemas de
infraestructura.

---

## Tres Ámbitos de Subsistema

PGX usa tres de los ámbitos de vida de subsistema de UE5, elegidos deliberadamente para
los requisitos de persistencia de cada sistema.

```
+----------------------------------------------------------+
|  UGameInstanceSubsystem                                  |
|  Lifetime: entire game session (editor PIE = one session)|
|                                                          |
|  Profile, GameFlow, Log, Save, PSO, LevelFlow, Loading, |
|  Audio (session), Message, EventHandler, Data Registry   |
|                                                          |
|  +----------------------------------------------------+  |
|  |  UWorldSubsystem                                   |  |
|  |  Lifetime: one UWorld (destroyed on level change)  |  |
|  |                                                    |  |
|  |  Audio (per-level mix), Construction               |  |
|  +----------------------------------------------------+  |
|                                                          |
+----------------------------------------------------------+

+----------------------------------------------------------+
|  UEngineSubsystem                                        |
|  Lifetime: entire editor session (survives PIE start/    |
|  stop, level changes, even map reloads)                  |
|                                                          |
|  Memory/GC Observability (MGOS)                          |
+----------------------------------------------------------+
```

**GameInstance** es el caballo de batalla. La mayoría de sistemas de PGX viven aquí porque
gestionan datos que persisten a través de las transiciones de nivel -- slots de guardado,
ajustes de audio, estado de flujo, overlays de pantalla de carga.

**World** se usa para sistemas que son inherentemente por nivel. El subsistema de mezcla
de audio gestiona el sonido espacial, las zonas de ambiente y las reglas de ducking que
son específicas del mapa actual. Construction gestiona la composición de actores que solo
tiene sentido dentro de un mundo cargado.

**Engine** se reserva para la observabilidad. El sistema de monitorización de memoria y GC
debe sobrevivir a las sesiones PIE para rastrear tendencias de asignación a lo largo de las
iteraciones de playtest. Usa el ticker de ámbito engine (no el world timer manager, que no
existe en este ámbito).

---

## Resolución de Config: Settings-First

Cada subsistema de PGX sigue el mismo patrón de inicialización data-driven:

```
Initialize()
  |
  +-- InitializeDependency<PreviousSubsystem>()
  |
  +-- Resolve Config DA from Project Settings
  |     |
  |     +-- Assigned? --> Read configuration values
  |     +-- Not assigned? --> Use compiled defaults, log warning
  |
  +-- Apply configuration
  |
  +-- Register console commands
  |
  +-- Fire "system ready" delegate
```

El Config Data Asset es un tipo de asset especializado que el desarrollador crea en el
Content Browser. Cada sistema tiene exactamente un tipo de config. El desarrollador lo
asigna en **Project Settings > PGX** -- un slot por sistema, determinista y explícito. Sin
ambigüedad sobre qué asset está activo.

Si no se asigna ningún asset de config, el sistema opera con valores por defecto sensatos.
Al desarrollador nunca se le obliga a crear configuración antes de tener un sistema
funcionando.

---

## Ciclo de Vida de Delegates: La Regla del Par Simétrico

El binding de delegates es la causa número uno de crashes en proyectos de Unreal Engine. El
patrón es siempre el mismo: el Sistema A liga un delegate al Sistema B durante la init,
luego el Sistema B se destruye antes de que A lo desligue. La próxima vez que el delegate de
B dispara (o se limpia), dereferencia un puntero obsoleto.

PGX impone un invariante simple: **cada bind tiene un unbind simétrico**.

```
GameInstance Subsystem:
  Initialize()    --> Bind delegates
  Deinitialize()  --> Unbind delegates    <-- symmetric pair

World Subsystem:
  Initialize()    --> Bind delegates
  Deinitialize()  --> Unbind delegates    <-- symmetric pair

Actor / Component:
  BeginPlay()     --> Bind delegates
  EndPlay()       --> Unbind delegates    <-- symmetric pair

Slate Widget:
  Construct()     --> Bind delegates
  ~Destructor()   --> Unbind delegates    <-- symmetric pair
```

No hay excepciones. Cada adición de delegate en el código tiene una eliminación
correspondiente en la función de teardown del mismo ámbito. Esto se aplica mediante
revisión de código y auditoría automatizada.

---

## Qué Pasa Cuando se Deshabilita un Plugin

La topología estrella significa que cualquier plugin L2 puede quitarse sin romper a los
demás. La cadena de inicialización lo maneja de forma natural:

```
Full chain:    Profile -> GameFlow -> Log -> Save -> PSO -> ...
Remove PSO:    Profile -> GameFlow -> Log -> Save -> [skip] -> Widget -> ...
```

Como `InitializeDependency` solo afecta al orden (no al enlace duro), quitar un plugin del
proyecto simplemente lo quita de la cadena. Los sistemas que seguían al sistema eliminado
siguen inicializándose -- simplemente ya no lo esperan. Los sistemas que consultaban al
sistema eliminado vía el message bus no reciben respuestas, lo cual manejan como los
estados null/vacíos esperados.

---

## Las Tres Excepciones de Topología Documentadas

La regla de la arquitectura estrella dice que los plugins L2 dependen solo de L1 Core. Tres
sistemas rompen esta regla con justificación explícita y documentada:

```
                        +-------------+
                        |  L1 Core    |
                        +------+------+
                               |
          +--------------------+--------------------+
          |                    |                    |
     +---------+         +---------+         +----------+
     |  Save   |         |  Audio  |         | GameFlow |
     +---------+         +---------+         +-----+----+
                                                   |
                                          +--------+--------+
                                          |                 |
                                    +---------+       +---------+
                                    | Loading |       |   PSO   |
                                    +---------+       +---------+
                                          |
                                    +---------+
                                    |   PSO   |  (also depends)
                                    +---------+
```

- **Loading depende de GameFlow**: La pantalla de carga debe poner la aplicación en un
  estado de flujo "loading" durante las transiciones. No puede hacerlo a través del message
  bus porque el cambio de estado debe ser síncrono e inmediato.
- **Loading depende de PSO**: La pantalla de carga se coordina con el precaché de shaders
  para mostrar progreso combinado. "Nivel 80% cargado + Shaders 60% compilados = 70% total."
- **PSO depende de GameFlow**: PSO activa o pausa la compilación de pipeline según el estado
  actual del juego (p. ej., pausar durante menús, reanudar en jugabilidad).

Estas tres son las únicas dependencias cross-L2 en runtime permitidas. Cualquier nueva
excepción requiere justificación arquitectónica explícita.

---

## Verificación por Consola

Cada sistema registra comandos de consola durante la inicialización. Esto significa que el
conjunto de comandos disponibles es en sí mismo una herramienta de diagnóstico:

```
> pgx.profile.status      // Profile budget summary
> pgx.gameflow.state      // Current tag per channel
> pgx.log.status          // Active sinks and verbosity
> pgx.save.status         // Slots, contexts, active save
> pgx.pso.status          // Compilation state and progress
> pgx.audio.status        // Backend, channels, pool usage
> pgx.registry.list       // All databases with entry counts
> pgx.message.status      // Channels, listeners, history size
> pgx.event.status        // Registered handlers, cache usage
```

Si falta un comando de consola, el sistema no se inicializó. La ausencia es el diagnóstico.

---

## Conclusiones Clave

1. **El orden es explícito, no emergente.** La cadena de diez sistemas se declara en código
   y la aplica el motor. No depende del orden de carga de módulos ni de la plataforma.

2. **Cada ámbito tiene una razón.** GameInstance para datos de sesión, World para datos de
   nivel, Engine para observabilidad. Ningún sistema está en el ámbito equivocado.

3. **La resolución de config es determinista.** Cada sistema lee su Config DA desde Project
   Settings -- un slot, un asset, sin ambigüedad.

4. **Los delegates son simétricos.** Cada bind tiene un unbind. El ámbito del ciclo de vida
   determina dónde vive cada par.

5. **Los plugins son removibles.** La topología estrella significa que cualquier plugin L2
   puede deshabilitarse sin fallos en cascada. Existen tres excepciones documentadas para
   sistemas que requieren coordinación síncrona.
