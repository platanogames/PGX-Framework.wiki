# Topología de Plugins -- Arquitectura Estrella para Frameworks UE5 Modulares

> PGX v0.4.0 | 33 Plugins (13 listos para producción + 19 en fase temprana) | Topología Estrella | 3 Excepciones Validadas

---

## El Problema

En la mayoría de proyectos de Unreal Engine, los plugins desarrollan dependencias orgánicas con el tiempo. El sistema de guardado necesita comprobar el estado del juego, así que añade una dependencia del plugin de game flow. El sistema de carga necesita reproducir un sonido, así que añade una dependencia del plugin de audio. El plugin de audio necesita saber cuándo termina la carga, así que añade una dependencia de vuelta hacia el plugin de loading.

En menos de un año, el grafo de dependencias se ve así:

```
    Save ----> GameFlow ----> Audio
      |            ^            |
      |            |            |
      +---> Loading <-----------+
               |
               +----> PSO ----> GameFlow
```

Ahora intenta quitar el plugin de Audio. Loading se rompe porque referencia a Audio. Save podría romperse porque Loading se rompió. GameFlow podría romperse porque cambió el orden de build. El proyecto se ha convertido en un monolito disfrazado de plugins.

Esto no es hipotético. Así es como evoluciona todo proyecto grande de UE sin enforcement estructural.

---

## La Solución: Topología Estrella

PGX impone una forma diferente. Cada plugin de característica (L2) depende de exactamente una cosa: el Core Runtime (L1). Ningún plugin de característica depende de otro plugin de característica. El grafo de dependencias es una estrella, no una telaraña.

```
                              +------------------+
                              |                  |
                              |   L1: Core       |
                              |   Runtime        |
                              |                  |
                              |  Message Bus     |
                              |  Event Handler   |
                              |  Data Registry   |
                              |  Construction    |
                              |  Profile         |
                              |  Log             |
                              |  Config          |
                              |                  |
                              +--------+---------+
                                       |
            +----------+------+--------+--------+------+----------+
            |          |      |        |        |      |          |
            v          v      v        v        v      v          v
        +------+  +-------+ +----+ +------+ +------+ +----+ +--------+
        | Save |  |GameFl.| |PSO | |Audio | |Load. | |MGOS| |LevelFl.|
        +------+  +-------+ +----+ +------+ +------+ +----+ +--------+

        Each box depends ONLY on L1. No horizontal arrows exist.
```

Cada flecha apunta hacia arriba, hacia L1. Ninguna flecha conecta dos nodos L2. Este es el invariante que hace modular a todo el framework.

---

## Las Tres Capas en Detalle

### Capa 1: Core Runtime

El centro de la estrella. Contiene sistemas de infraestructura que cualquier plugin de característica podría necesitar:

- **Message Bus**: Mensajería publish-subscribe tipada. Cualquier plugin puede emitir en un canal con tag. Cualquier plugin puede suscribirse. Emisor y suscriptor no se conocen.
- **Event Handler**: Resolución de comportamiento data-driven. Enruta eventos a handlers por Gameplay Tag. Soporta ordenación por prioridad, políticas de ciclo de vida (singleton, cached, ephemeral) y telemetría.
- **Data Registry**: Descubrimiento y búsqueda de assets en runtime por tag.
- **Construction System**: Composición de actores data-driven mediante Data Assets.
- **Profile**: Capacidades de plataforma, presupuestos y detección de características.
- **Log**: Logging estructurado polimórfico con renderizado específico por dominio.
- **Configuration**: Gestión de ajustes a nivel de sistema.

L1 depende solo de los módulos core de Unreal Engine. No tiene dependencias externas.

### Capa 2: Feature Plugins

Los radios de la estrella. Cada plugin resuelve un problema específico:

| Plugin | Alcance |
|--------|-------|
| **Save** | Persistencia: slots, auto-guardado, versionado, compresión, E/S asíncrona, migración |
| **GameFlow** | Máquina de estados: fases multi-canal, transiciones dirigidas por tags, validación |
| **PSO** | Precalentamiento de shaders: compilación de pipeline por lotes, control de concurrencia |
| **Audio** | Gestión de sonido: doble backend, mezcla de 5 capas, ducking, HDR, música, diálogo |
| **Loading** | Transiciones de nivel: timing determinista, carga asíncrona, pantallas de carga |
| **LevelFlow** | Orquestación de nivel: gestión de sub-niveles, coordinación de transiciones |
| **MGOS** | Observabilidad de GC: monitorización basada en inferencia, detección de fugas, perfilado |

Cada uno de estos plugins declara una única dependencia de build hacia L1. Esa es la garantía estructural.

Diecinueve slots L2 adicionales están en fase temprana (Input, Camera, UI, Ability, Inventory, Interaction, Spawn, AI, Animation, Materials, VFX, Cinematic, Multiplayer, Online, Colony, Crafting, Environment, Trade, Vehicles) con la estructura de plugin lista, en desarrollo activo.

### Tool Plugins

Plugins solo de editor que no corren en builds de distribución:

| Plugin | Propósito |
|--------|---------|
| **Editor Tools** | System observer, test dashboard, visual showcase |
| **Docs** | Visor de documentación Markdown en el editor |
| **Sim Harness** | Testing de inyección profunda en 13 sistemas |
| **Scaffold** | Scaffolding automatizado de proyectos con plantillas |
| **Version Control** | Integración Git para el flujo de trabajo del editor |

Los tool plugins pueden referenciar módulos Runtime de L2 en su código de editor (para paneles inspector y factories), pero esto es solo de editor -- sin acoplamiento en runtime.

---

## Las Tres Excepciones Validadas

La pureza arquitectónica tiene un coste. Hay tres lugares donde la topología estrella se dobla porque el orden determinista no puede lograrse mediante el message bus.

### Excepción 1: Loading depende de GameFlow

**Por qué**: El sistema de carga gestiona las transiciones de nivel. Antes de iniciar una transición, debe verificar el estado actual del game flow. Una transición durante un estado inválido (por ejemplo, durante una cinemática que no debe interrumpirse) causa condiciones de carrera. El sistema de carga consulta el estado del game flow de forma síncrona en el momento de la transición.

**Por qué no el message bus**: El message bus es asíncrono. Loading necesita una respuesta síncrona y garantizada: "¿Es seguro hacer la transición ahora mismo?" Un mensaje con respuesta eventual introduce incertidumbre de timing que podría hacer que la transición empiece antes de que llegue la respuesta.

### Excepción 2: Loading depende de PSO

**Por qué**: Cuando carga un nivel, los Pipeline State Objects (shaders) deben compilarse antes de que el jugador vea el nivel. El sistema de carga coordina esto comprobando el estado del precalentamiento de PSO. Si el nivel se muestra antes de que PSO termine, el jugador experimenta tirones visibles mientras los shaders se compilan bajo demanda.

**Por qué no el message bus**: La misma razón. Loading necesita condicionar la visualización del nivel a la finalización de PSO. Un mensaje asíncrono podría llegar después de que el nivel ya sea visible.

### Excepción 3: PSO depende de GameFlow

**Por qué**: Estados de juego distintos requieren pipelines de shaders distintos. Los shaders de menú difieren de los de jugabilidad. El sistema PSO debe saber cuándo cambia el estado del juego para activar el conjunto correcto de pipelines. Si PSO no rastrea el estado del game flow, o bien precalienta todo (desperdiciando memoria) o precalienta el conjunto equivocado (causando tirones en las transiciones de estado).

**Por qué no el message bus**: PSO debe activar el conjunto correcto de pipelines antes de que ocurra cualquier renderizado en el nuevo estado. Una notificación del message bus llegaría durante la transición de estado, lo que puede ser demasiado tarde para el primer frame.

### El Triángulo

Estas tres excepciones forman un pequeño triángulo autocontenido:

```
            +----------+
            | GameFlow |
            +----+-----+
                 ^  ^
                 |   \
                 |    \
            +----+     +-----+
            |Load.|----->| PSO |
            +-----+     +-----+
```

Ningún otro plugin L2 participa en este triángulo. No se han añadido nuevas excepciones desde que se diseñó la arquitectura. El manifest del workspace codifica estas excepciones, y el script de validación de CI rechaza cualquier configuración de build que añada una nueva dependencia L2-a-L2 sin actualizar la lista de excepciones.

---

## ¿Qué Pasa Cuando Quitas un Plugin?

Esta es la prueba real de la modularidad. Considera quitar el plugin de Audio:

1. Borra la carpeta del plugin de Audio.
2. Quítalo del manifest del workspace.
3. Compila.

Nada más se rompe. El sistema de Save sigue funcionando. GameFlow sigue funcionando. Loading sigue funcionando. Cualquier código que se comunicara con Audio a través del message bus simplemente envía mensajes que nadie recibe -- lo cual es seguro por diseño (el message bus no da error con mensajes no entregados).

El único código que referencia a Audio directamente es:
- El propio panel inspector de editor de Audio (que desaparece con el plugin)
- Los tool plugins que referencian a Audio para testing (que detectan con elegancia el subsistema ausente)

Esto no es teórico. Durante el desarrollo, se han deshabilitado plugins temporalmente para depurar. El framework compila y corre con cualquier subconjunto de plugins L2 presentes.

### El Modelo de Distribución

Como cada plugin L2 depende solo de L1, cualquier plugin puede distribuirse de forma independiente:

```
    Minimal distribution:     L1 Core
    Save-only distribution:   L1 Core + Save
    Audio-only distribution:  L1 Core + Audio
    Full distribution:        L1 Core + all L2 + Tools
```

Un estudio que solo necesita el sistema de Save obtiene L1 y Save. No pagan por Audio, PSO o Loading en tamaño binario, tiempo de compilación o complejidad.

---

## Referencias Cruzadas de Módulos de Editor

La regla de la topología estrella aplica a los módulos de **runtime**. Los módulos de editor (que solo existen en el Editor de Unreal, no en builds de distribución) tienen una regla distinta, más permisiva.

Los módulos de editor pueden referenciar módulos Runtime de L2 para:
- **Factories**: Crear Data Assets de cualquier sistema desde el Content Browser
- **Paneles inspector**: Mostrar datos en vivo de cualquier subsistema
- **Type actions**: Asignar colores y categorías a los tipos de Data Asset
- **Snapshots del observer**: Recoger el estado de todos los subsistemas para el system observer

Esto es seguro porque los módulos de editor no se distribuyen. No introducen acoplamiento en runtime. Un juego compilado para distribución contiene solo módulos de runtime, y esos módulos de runtime siguen la topología estrella estricta.

```
    RUNTIME (shipping build):          EDITOR (development only):

    L1 Core <--- L2 Save              CoreEditor ---> SaveRuntime
    L1 Core <--- L2 Audio             CoreEditor ---> AudioRuntime
    L1 Core <--- L2 PSO               CoreEditor ---> PSORuntime
                                       (for factories, inspectors,
                                        type actions)
```

---

## Cómo se Impone la Topología

La topología estrella no es una guía. Se impone a múltiples niveles:

**Sistema de build**: La configuración de build de cada plugin L2 lista solo L1 como dependencia de runtime. La herramienta de build rechaza dependencias desconocidas.

**Manifest del workspace**: Un archivo JSON legible por máquina declara cada plugin, su capa y sus dependencias permitidas. Las tres excepciones se codifican explícitamente con cadenas de justificación.

**Script de validación**: Un script de Python compatible con CI lee el manifest del workspace, escanea las configuraciones de build y verifica que el grafo de dependencias real coincide con la topología declarada. Cualquier desviación hace fallar la validación.

**Revisión de código**: La checklist de 15 entregables incluye un paso de verificación de dependencias de build. Un sistema no puede marcarse como completo si su configuración de build viola la topología.

---

## Escalar la Estrella

### Añadir un Nuevo Plugin L2

1. Crea una nueva carpeta de plugin con módulo Runtime (y opcionalmente Editor).
2. Añade la única dependencia de L1 a la configuración de build.
3. Registra el plugin en el manifest del workspace.
4. Implementa los 15 entregables por sistema.

Los 33 plugins existentes no cambian. Los tiempos de build aumentan solo por el coste de compilación del nuevo módulo, no proporcionalmente al tamaño del framework. El grafo de dependencias gana un nuevo radio.

### Cuando la Estrella No Basta

Algunos sistemas futuros podrían requerir nuevas excepciones L2-a-L2. La posición del framework es pragmática: las excepciones se permiten cuando se justifican por requisitos técnicos duros (orden determinista, consultas síncronas, dependencias de orden de carga). Nunca se permiten por conveniencia ("sería más fácil llamar a Audio directamente desde Save").

El listón para una nueva excepción:
1. Demostrar que el message bus no puede resolver el problema por requisitos de timing.
2. Documentar la justificación en el manifest del workspace.
3. Actualizar el script de validación para aceptar la nueva excepción.
4. Hacer que la excepción se revise como parte de la checklist de finalización del sistema.

En la práctica, las tres excepciones originales han bastado para 13 sistemas en producción y 19 sistemas en fase temprana. La topología estrella se ha mantenido.

---

## Comunicación a Través del Centro

Si los plugins L2 no pueden referenciarse entre sí, ¿cómo se coordinan? A través de los servicios de infraestructura de L1 que actúan de intermediarios.

### El Message Bus

El Message Bus es un sistema publish-subscribe tipado. Cualquier plugin emite un mensaje en un canal con tag. Cualquier plugin se suscribe a ese canal. El emisor no sabe quién escucha. El oyente no sabe quién emite.

```
    Save System                              Audio System
    +-----------+                            +-----------+
    |           |                            |           |
    | completes |----> Message Bus ----+---->| plays     |
    | auto-save |      (L1)           |     | confirm   |
    |           |                     |     | sound     |
    +-----------+                     |     +-----------+
                                      |
                                      |     Loading System
                                      |     +-----------+
                                      |     |           |
                                      +---->| notes     |
                                            | safe to   |
                                            | transition|
                                            +-----------+
```

Save, Audio y Loading nunca se referencian entre sí. Referencian al Message Bus, que es parte de L1. La topología estrella se preserva.

### El Event Handler

Para casos donde varios sistemas podrían responder al mismo evento y el orden importa, el bus Event Handler provee:
- Ordenación por prioridad (qué handler corre primero)
- Políticas de ciclo de vida (handlers singleton, cached, ephemeral)
- Telemetría (qué handlers dispararon, cuánto tardaron)

El Event Handler también es parte de L1, así que todos los plugins pueden usarlo sin acoplamiento L2-a-L2.

### Cuando la Comunicación No Basta

Las tres excepciones existen precisamente porque el message bus no puede resolver todos los problemas de coordinación. Cuando el Sistema A necesita una respuesta síncrona y determinista del Sistema B antes de continuar -- no una notificación eventual, sino una consulta de estado garantizada -- el message bus introduce un riesgo de timing inaceptable. Ahí es cuando se justifica una dependencia directa.

La regla es: **si el message bus puede resolverlo, usa el message bus. Si no puede, justifica la excepción.**

---

## Los Beneficios Prácticos

### Tiempo de Build

En una topología de telaraña, añadir un nuevo módulo puede aumentar los tiempos de compilación de los módulos que dependen de él transitivamente. En una topología estrella, añadir un nuevo módulo L2 aumenta el tiempo de compilación exactamente por el coste de compilación del propio módulo nuevo. Ningún módulo existente recompila.

### Depuración

Cuando aparece un bug en el sistema de Save, la superficie de depuración es: el código del plugin de Save y el código de L1. Eso es todo. Ningún otro plugin L2 puede causar un bug en Save porque ningún otro plugin L2 puede afectar la ejecución de Save. La topología estrella crea aislamiento de fallos natural.

### Onboarding

Un nuevo miembro del equipo que necesita trabajar en el sistema de Audio lee: el plugin de Audio y L1. No necesita entender Save, GameFlow, PSO o Loading. Cada radio de la estrella es una base de código autocontenida que puede entenderse de forma independiente.

### Versionado

Si un fix de bug solo afecta al plugin de Audio, solo el plugin de Audio cambia. El número de versión de ningún otro plugin L2 avanza. La topología estrella hace posible rastrear cambios a nivel de plugin, no de framework.

---

## Resumen: Por qué Importa la Topología Estrella

La mayoría de frameworks de UE5 optimizan primero por características y segundo por modularidad. PGX invierte la prioridad. La topología estrella es la restricción arquitectónica que hace posible todo lo demás:

- Distribución independiente de cualquier plugin
- Eliminación limpia sin fallos en cascada
- Escalado lineal del tiempo de build
- Grafo de dependencias predecible para cualquier tamaño de equipo
- Integridad estructural aplicable por CI
- Aislamiento de fallos natural para depuración
- Bases de código autocontenidas para onboarding

El coste son tres excepciones validadas y la disciplina de enrutar toda la comunicación entre plugins a través del message bus de L1. Para 13 sistemas en producción y subiendo, ese coste ha valido la pena.
