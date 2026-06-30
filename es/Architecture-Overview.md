# Vista General de Arquitectura

> PGX v0.4.0 | Unreal Engine 5.6.1 | Apache-2.0 | 33 Plugins (13 listos para producción + 19 en fase temprana) | 13 Sistemas en Producción

---

## El Problema que PGX Resuelve

Todo proyecto de Unreal Engine empieza igual. Un equipo pequeño crea un sistema de guardado. Luego una pantalla de carga. Luego una máquina de estados de juego. Luego gestión de audio. Luego precalentamiento de shaders. Cada proyecto reconstruye estos sistemas desde cero, con patrones inconsistentes, interfaces sin documentar e interdependencias frágiles.

Seis meses después, alguien pregunta: "¿Dónde está la configuración del timeout de la pantalla de carga?" La respuesta es: "Mira el constructor de C++, el archivo ini, los developer settings y quizá un valor por defecto de Blueprint. Depende de quién lo escribiera."

PGX existe para eliminar esa respuesta. Cada sistema sigue el mismo patrón. La configuración vive en el mismo tipo de asset. Los comandos de consola siguen la misma convención de nombres. Los paneles de editor siguen las mismas reglas de layout. Un desarrollador que ha aprendido un sistema de PGX ya sabe cómo usar el siguiente.

Esto no es una plantilla. Las plantillas te dan un punto de partida y luego estás solo. PGX es **middleware** — una capa arquitectónica entre el Unreal Engine puro y el código de tu juego. Tú aportas el diseño del juego. PGX aporta los cimientos de ingeniería.

---

## Tres Capas

PGX se construye sobre un modelo de tres capas. Cada capa tiene una responsabilidad clara y una dirección de dependencia estricta: las capas solo dependen hacia abajo, nunca hacia arriba ni hacia los lados.

```
    +-------------------------------------------------+
    |                                                 |
    |            TEMPLATE LAYER (Your Game)           |
    |      Your actors, your game modes, your UI      |
    |      Consumes L1 + L2 via BP or C++             |
    |                                                 |
    +-------------------------------------------------+
                          |
                          | depends on
                          v
    +-------------------------------------------------+
    |                                                 |
    |          L2: FEATURE PLUGINS (25 slots)         |
    |                                                 |
    |   Save   GameFlow   PSO   Audio   Loading       |
    |   LevelFlow   MGOS   Profile   Log   ...        |
    |                                                 |
    |   Each plugin depends ONLY on L1 Core Runtime   |
    |   No L2-to-L2 runtime dependencies              |
    |                                                 |
    +-------------------------------------------------+
                          |
                          | depends on
                          v
    +-------------------------------------------------+
    |                                                 |
    |          L1: CORE RUNTIME (Foundation)           |
    |                                                 |
    |   Message Bus    Event Handler    Data Registry  |
    |   Construction   Profile    Log    Config        |
    |                                                 |
    |   Base classes, interfaces, shared tags,         |
    |   object pool, state machine                    |
    |                                                 |
    +-------------------------------------------------+
```

### Capa 1 -- Core Runtime

Los cimientos. Contiene infraestructura que cualquier sistema podría necesitar: un message bus tipado para comunicación entre plugins, un event handler bus para resolución de comportamiento data-driven, un data registry para búsqueda de assets en runtime, un sistema de construcción para composición de actores data-driven, perfilado de plataforma, logging estructurado y gestión de configuración.

Cada plugin L2 depende de L1. L1 no depende de nada salvo del propio Unreal Engine.

### Capa 2 -- Feature Plugins

Sistemas independientes que resuelven problemas específicos del desarrollo de juegos. Guardado/carga con slots, auto-guardado, versionado y migración. Máquinas de estado de juego con fases multi-canal. Precalentamiento de PSO (Pipeline State Object) para eliminar tirones de shaders. Gestión de audio con doble backend. Transiciones de nivel con timing determinista. Observabilidad del recolector de basura.

La restricción clave: **cada plugin L2 depende solo de L1**. Nunca dependen entre sí en runtime. Esta es la regla de la topología estrella, y es la decisión arquitectónica más importante de PGX.

### Capa Template

Tu juego. PGX no provee lógica de juego, ni player controllers, ni HUDs, ni menús. Consumes los sistemas de PGX mediante Blueprints o C++, los configuras mediante Data Assets y los extiendes mediante class overrides. PGX es la infraestructura; la capa template es donde vive tu juego.

---

## ¿Por qué Tres Capas?

La alternativa es lo que hace la mayoría de proyectos: una colección plana de módulos con dependencias ad-hoc. El Módulo A incluye al Módulo B que incluye al Módulo C. Cuando quieres distribuir el Módulo A sin el Módulo C, descubres que están enredados. Cuando quieres reutilizar el Módulo B en otro proyecto, descubres que arrastra medio código.

Tres capas resuelven tres problemas:

**Aislamiento.** Un plugin L2 no puede conocer a otro plugin L2. Si el sistema de Save necesita comunicarse con el de Audio, lo hace a través del Message Bus de L1. Esto significa que puedes quitar el plugin de Audio entero y el de Save sigue funcionando. Sin recompilar. Sin referencias rotas. Sin fallos en cascada.

**Reutilización.** Cualquier plugin L2 puede distribuirse de forma independiente. Solo necesita L1 para funcionar. Un estudio que solo quiere el sistema de Save no tiene que cargar con Audio, PSO o Loading.

**Escalabilidad.** Los nuevos sistemas se añaden como nuevos plugins L2. Dependen de L1 y de nada más. Los plugins existentes no necesitan cambiar. El build no se ralentiza. El grafo de dependencias no se vuelve más complejo.

---

## Topología Estrella

El grafo de dependencias de PGX parece una estrella, no una telaraña:

```
                         +-------------+
                         |   L1 Core   |
                         |   Runtime   |
                         +------+------+
                                |
          +----------+----------+----------+----------+
          |          |          |          |          |
          v          v          v          v          v
      +------+  +--------+  +-----+  +-------+  +-------+
      | Save |  |GameFlow|  | PSO |  | Audio |  |Loading|
      +------+  +--------+  +-----+  +-------+  +-------+
          |          |          |          |          |
          v          v          v          v          v
      +------+  +--------+  +-----+  +-------+  +-------+
      | MGOS |  |LevelFl.|  | Log |  |Profile|  |DataReg|
      +------+  +--------+  +-----+  +-------+  +-------+
```

Cada flecha apunta hacia dentro, hacia L1. Ninguna flecha conecta los nodos exteriores entre sí.

Esto se aplica a nivel del sistema de build. Si un plugin L2 añade una dependencia de build hacia otro plugin L2, el script de validación de CI lo detecta y hace fallar el build. La regla es estructural, no aspiracional.

### Las Tres Excepciones

La pureza arquitectónica es valiosa, pero distribuir software lo es más. PGX tiene exactamente tres dependencias L2-a-L2 en runtime, cada una justificada por requisitos técnicos duros:

1. **Loading depende de GameFlow.** El sistema de carga necesita conocer el estado actual del game flow para determinar cuándo es seguro iniciar una transición de nivel. Sin esto, la pantalla de carga podría iniciar una transición durante un estado inválido, causando condiciones de carrera.

2. **Loading depende de PSO.** El sistema de carga coordina el precalentamiento de Pipeline State Objects antes de mostrar el nivel. Si loading no conoce el estado de PSO, el jugador ve el nivel antes de que los shaders estén compilados, causando tirones visibles.

3. **PSO depende de GameFlow.** El sistema PSO necesita saber cuándo cambia el estado del juego para activar el conjunto correcto de pipelines de shaders. Los pipelines de menú difieren de los de jugabilidad, y PSO debe cambiar en el momento adecuado.

Estas tres excepciones forman un pequeño triángulo en la intersección de carga, renderizado y gestión de estado. Están documentadas en el manifest del workspace, validadas por el pipeline de CI y justificadas por requisitos de orden de carga que no pueden resolverse solo con el message bus (porque el message bus introduce incertidumbre de timing, y estos sistemas requieren orden determinista).

No se han añadido nuevas excepciones L2-a-L2 desde que se estableció la arquitectura. Cualquier excepción futura requeriría justificación y validación explícitas.

---

## El Ecosistema de Plugins

PGX v0.4.0 contiene 33 plugins organizados en las tres capas:

### L1 -- Foundation (1 Plugin, Múltiples Sistemas)

El plugin Core contiene todos los sistemas de infraestructura:

| Sistema | Qué Resuelve |
|--------|---------------|
| **Message Bus** | Mensajería pub/sub tipada entre dos sistemas cualesquiera, con canales, historial y listeners asíncronos |
| **Event Handler** | Resolución de comportamiento data-driven -- enruta eventos a handlers por tag, con gestión de ciclo de vida y telemetría |
| **Data Registry** | Búsqueda de assets en runtime -- registra Data Assets y consúltalos por tag en runtime |
| **Construction** | Composición de actores data-driven -- define qué componentes y propiedades recibe un actor mediante Data Assets, no código |
| **Profile** | Capacidades de plataforma, presupuestos y feature flags -- detecta el hardware y configura los sistemas en consecuencia |
| **Log** | Logging estructurado polimórfico con 13 renderers de dominio, barras de filtro y visualización en el editor |
| **Config** | Gestión de configuración y dashboard |

### L2 -- Feature Plugins (25 slots, 7 en Producción)

| Plugin | Estado | Qué Resuelve |
|--------|--------|---------------|
| **Save** | Producción | Guardado/carga completo: slots, auto-guardado, versionado, compresión, E/S asíncrona, separación por dominios, cadenas de migración |
| **GameFlow** | Producción | Máquina de estados de juego multi-canal con fases dirigidas por tags y reglas de validación |
| **PSO** | Producción | Precalentamiento de Pipeline State Objects: carga por lotes, políticas de concurrencia, auto-poblado |
| **Audio** | Producción | Gestión de audio de doble backend: legacy + modulation, mezcla de 5 capas, ducking, HDR, música, diálogo |
| **Loading** | Producción | Transiciones de nivel: timing determinista, carga asíncrona, pantallas de carga, streaming de sub-niveles |
| **LevelFlow** | Producción | Gestión de flujo de nivel, orquestación de sub-niveles, coordinación de transiciones |
| **MGOS** | Producción | Observabilidad del recolector de basura: monitorización basada en inferencia, detección de fugas, perfilado de comportamiento |
| Input hasta Cinematic | En fase temprana | 19 sistemas con la estructura de plugin lista, en desarrollo activo |

### Tool Plugins (7 en Producción)

| Plugin | Qué Hace |
|--------|-------------|
| **Editor Tools** | System observer, test dashboard, visual showcase, gestión de paneles |
| **Docs** | Visor de documentación Markdown en el editor con renderizado nativo en Slate |
| **Sim Harness** | Harness de simulación y testing con inyección profunda en 13 sistemas |
| **Scaffold** | Scaffolding automatizado de proyectos con plantillas y ejecución transaccional |
| **Tutorials** | Sistema de tutoriales interactivos (18 tutoriales bilingües EN/ES) |

Más la integración de Version Control para soporte del flujo de trabajo Git.

---

## Entregables por Sistema

Cada sistema en producción de PGX entrega los mismos 15 artefactos. Esto no es una sugerencia. Es una checklist que bloquea que un sistema se marque como completo.

| # | Entregable | Propósito |
|---|------------|---------|
| 1 | **Types** | Enums, structs, declaraciones de dynamic delegates |
| 2 | **Subsystem** | Clase de lógica central (ámbito GameInstance, World o Engine) |
| 3 | **Delegates** | Header de delegate nativo para binding desde C++ |
| 4 | **Config Data Asset** | Toda la configuración vía Data Asset, auto-descubierto en la inicialización |
| 5 | **Gameplay Tags** | Tags específicos del sistema con ramas de propiedad documentadas |
| 6 | **Console Commands** | Inspección y depuración en runtime, registrados en la inicialización |
| 7 | **Blueprint Library** | Funciones estáticas llamables desde Blueprint para diseñadores |
| 8 | **Test Utility** | Siete funciones de test estandarizadas por sistema |
| 9 | **Inspector Panel** | Panel de editor acoplable que muestra datos en vivo de PIE |
| 10 | **Content Browser Factories** | Creación con clic derecho de todos los Data Assets del sistema |
| 11 | **Toolbar Entry** | Acceso rápido desde la barra de herramientas de PGX |
| 12 | **Architecture Document** | Documentación técnica del sistema |
| 13 | **Usage Guide** | Documentación de uso para desarrolladores |
| 14 | **Testing Guide** | Cómo testear el sistema |
| 15 | **Inspector Guide** | Cómo usar el panel de editor |

Trece sistemas han completado esta checklist. Cada sistema que se desvía documenta qué ítems no son aplicables y por qué. Por ejemplo, el sistema Construction es solo-datos (sin subsistema propio), así que los ítems 2, 3, 6, 7, 8 y 9 se marcan como no aplicables. El sistema MGOS corre a nivel Engine (no GameInstance), así que su Blueprint Library no aplica -- no puedes llamar funciones de un Engine subsystem desde un contexto de Blueprint.

### ¿Por qué 15 ítems?

Porque la causa número uno de "incompleto" en la historia del proyecto era olvidar el cableado del editor. Un sistema compilaba, pasaba los tests y tenía documentación -- pero faltaba la factory del Content Browser, o no se registraba la entrada de la barra de herramientas, o no se spawneaba el panel inspector. Trece ítems específicos de cableado del editor se rastrean por separado como checklist obligatoria.

La regla de los 15 entregables existe porque **un sistema no está hecho cuando funciona. Está hecho cuando está limpio, documentado, cableado en el editor y es descubrible por un desarrollador que nunca lo ha visto antes.**

---

## Orden de Inicialización

Los sistemas de PGX se inicializan en un orden determinista. Esto importa porque algunos sistemas dependen de que otros estén listos primero:

```
  Profile --> GameFlow --> Log --> Save --> PSO --> Widget --> Audio --> Registry --> Message --> EventHandler
```

Profile se inicializa primero porque todos los demás sistemas pueden consultar capacidades de plataforma durante su propia configuración. GameFlow se inicializa segundo porque la máquina de estados debe estar lista antes que los sistemas que reaccionan a cambios de estado. Log se inicializa tercero porque todos los sistemas posteriores loguearán durante su inicialización.

Este orden es explícito, no descubierto. Cada sistema declara su prioridad, y el motor la respeta. Si un sistema intenta inicializarse antes que sus dependencias, el framework loguea un aviso y el grafo de dependencias hace visible el problema.

---

## Comunicación entre Plugins

Si los plugins L2 no pueden depender entre sí, ¿cómo se comunican?

A través del **Message Bus**. El L1 Core Runtime provee un sistema de mensajería publish-subscribe tipado. Cualquier sistema puede emitir un mensaje en un canal con tag. Cualquier sistema puede suscribirse a ese canal. El emisor no sabe quién escucha. El suscriptor no sabe quién emite.

Flujo de ejemplo: cuando el sistema Save completa un auto-guardado, emite un mensaje en el canal "save completed". El sistema Audio se suscribe a ese canal para reproducir un sonido de confirmación. El sistema Loading se suscribe para saber que es seguro hacer la transición. Ni Save, ni Audio, ni Loading se referencian directamente.

Para resolución de comportamiento determinista (donde varios handlers podrían responder al mismo evento), el bus **Event Handler** provee ordenación por prioridad, gestión de ciclo de vida (handlers singleton, cached o ephemeral) y telemetría.

---

## Los Números

| Métrica | Valor |
|--------|-------|
| Plugins | **33** (1 L1, 25 L2, 7 tool) |
| Sistemas en producción | **13** |
| Archivos de código | **1.300+** |
| Tipos de Data Asset | **58** |
| Paneles de editor | **25** NomadTabs acoplables |
| Comandos de consola | **95+** |
| Nodos Blueprint | **170+** |
| Gameplay tags | **180+** |
| Funciones de test | **95+** |
| Iconos SVG personalizados | **28** |
| Archivos de documentación | **90+** |
| Avisos de análisis estático corregidos | **957** |
| Excepciones L2-a-L2 en runtime | **3** (validadas, documentadas) |
| Entregables por sistema | **15** (checklist forzada) |
| Ítems de checklist de cableado de editor | **13** por sistema |

---

## La Integración del Editor como Arquitectura

La mayoría de frameworks tratan las herramientas de editor como una ocurrencia tardía -- algo añadido después de que los sistemas de runtime estén completos. PGX trata la experiencia del editor como un entregable arquitectónico de primera clase, igual de importante que la API de runtime.

Cada sistema en producción se distribuye con un **panel inspector** -- una pestaña Slate acoplable que muestra datos en vivo durante las sesiones Play-In-Editor. El inspector de Save muestra estados de slots y temporizadores de auto-guardado. El inspector de GameFlow muestra visualización de fases multi-canal. El inspector de Audio muestra sonidos activos, capas de mezcla y estado del backend. Estas no son herramientas solo de depuración. Son la forma principal en que los desarrolladores verifican que su configuración funciona.

### La Barra de Herramientas

Una barra de herramientas unificada de PGX provee acceso rápido a los 25 paneles inspector, organizados por sistema. Los pines de acceso rápido permiten a los desarrolladores acoplar sus paneles más usados. La barra también aloja el system observer (un dashboard en vivo de todos los estados de subsistemas), el test dashboard (ejecuta todos los tests de sistema con resultados codificados por color) y atajos a la documentación.

### Content Browser

La extensión del Content Browser añade una sección dedicada de PGX al menú de clic derecho. Los 58 tipos de Data Asset están organizados por sistema con iconos codificados por color. Las entradas de creación de Blueprint dejan a los diseñadores crear Blueprints específicos del proyecto derivados de clases base de PGX. El lenguaje visual -- colores, iconos, categorías -- permite identificar qué sistema posee un asset sin leer su nombre.

### El Sistema de Diseño

Los paneles de PGX siguen un visual construction system con tokens de diseño compartidos -- fuentes, colores, espaciado y colores de acento se definen en una única fuente de verdad. Once widgets atómicos (barras de acento, divisores de sección, KPI chips, status badges, barras de pie y más) aseguran consistencia visual en los 25 paneles. Diez dogmas de diseño de UX gobiernan las decisiones de layout. El resultado es que cada panel parece pertenecer al mismo producto, no escrito por trece desarrolladores distintos en trece días distintos.

### Por qué Esto Importa Arquitectónicamente

Las herramientas de editor revelan problemas arquitectónicos que los tests unitarios no detectan. Si un panel inspector no puede mostrar el estado de un sistema, el estado no es observable. Si un Data Asset no puede crearse desde el Content Browser, falta la factory. Si un comando de consola no aparece en la lista de comandos, no se registró.

La checklist de cableado de editor de 13 ítems existe porque estos fallos son silenciosos. El sistema compila. Los tests pasan. Pero un desarrollador que abre el editor por primera vez no encuentra nada. Hacer de la integración del editor un entregable -- no un extra -- asegura que cada sistema sea descubrible desde el primer día.

---

## Disciplina de Ingeniería

La arquitectura sin enforcement es aspiración. PGX codifica sus estándares de ingeniería en ocho reglas numeradas (S0 a S7) que gobiernan cada línea de código.

**S0: Disciplina del Core C++ de UE5.** Once reglas para seguridad de memoria, recolección de basura y ciclo de vida de UObject. Cada puntero tiene el markup de propiedad correcto. Cada referencia está rastreada. Cada inicialización es explícita.

**S1: Guarda del Ciclo de Vida de Delegates.** Cada binding de delegate tiene un unbinding simétrico. Esta es la causa número uno de crashes en proyectos de UE5 -- un delegate que dispara hacia un objeto destruido. PGX fuerza la simetría bind/unbind a nivel de patrón, con reglas de verificación para cada llamada de delegate.

**S2: Sincronización de Verdad de Contrato.** La documentación debe coincidir con el código. Cuando un sistema cambia, toda la documentación debe actualizarse en la misma sesión. La documentación obsoleta se trata como un defecto.

**S3: Integridad de Dependencias de Build.** Cada include implica una dependencia de build. Las dependencias son mínimas y correctas. Sin dependencias L2-a-L2 en runtime (enforcement de topología estrella).

**S4: Única Fuente de Verdad.** Metadatos, configuración y datos de visualización viven en una ubicación canónica. Si el mismo dato aparece en dos archivos, uno de ellos está mal.

**S5: Honestidad de las Herramientas.** Sin botones placeholder. Sin cadenas TODO en texto de cara al usuario. Sin datos de test hardcodeados en paneles inspector. Si una característica no está implementada, su UI no existe.

**S6: Definición de Hecho Lista para Auditoría.** Un sistema no está hecho cuando compila. Está hecho cuando compila con cero avisos, los 15 entregables están completos, la documentación está al día y la checklist de cableado de editor está satisfecha.

**S7: Higiene de Logging.** Cada sistema tiene su propia categoría de log. Sin salida de log temporal en código de producción. La inicialización y el apagado siempre se loguean. Las severidades de aviso y error se usan correctamente.

### Análisis Estático

PGX integra clang-tidy con una configuración de tres capas (proyecto, plugin, archivo) y 30 checks activos. Un orquestador en Python ejecuta el análisis por plugin con caché incremental, generando informes en Markdown y JSON. Se han resuelto 957 avisos en todo el código. Una doctrina de auditoría (13 reglas) gobierna cómo se triagean, difieren o suprimen los avisos.

---

## ¿Qué Necesita Entender un Evaluador?

Si estás evaluando PGX para un estudio, un curso o una revisión técnica, estas son las conclusiones clave:

**Es un framework, no una plantilla.** PGX provee sistemas, no lógica de juego. Construyes tu juego encima.

**Es data-driven.** Toda la configuración fluye por Data Assets. Sin archivos ini, sin constructores hardcodeados, sin constantes dispersas. Un tipo de asset, un flujo de trabajo para cada sistema.

**Es modular por construcción, no por convención.** La topología estrella se aplica a nivel del sistema de build. No puedes crear accidentalmente una dependencia L2-a-L2. Si lo intentas, el build falla.

**Está integrado con el editor.** Cada sistema tiene un panel inspector acoplable con datos en vivo de runtime, integración con el Content Browser para creación de assets, entradas de barra de herramientas para acceso rápido y comandos de consola para depuración. La experiencia del editor es un entregable de primera clase, no una ocurrencia tardía.

**Está documentado uniformemente.** Cada sistema tiene los mismos cuatro archivos de documentación: arquitectura, uso, testing y guía de inspector. Cada sistema sigue las mismas convenciones de nombres para clases, tags, comandos de consola, categorías de Blueprint y categorías de log.

**Está testeado y auditado.** 957 avisos de análisis estático resueltos mediante integración con clang-tidy. Cada sistema tiene utilidades de test estandarizadas. Un simulation harness ejercita 160+ llamadas a la API en los 13 sistemas en producción.

**Está diseñado para una persona o para cincuenta.** Los patrones son lo bastante simples para que un desarrollador en solitario los use desde el primer día, y lo bastante consistentes para que un equipo de cincuenta navegue sin fricción.

---

## En qué se Diferencia de Otros Enfoques

### vs. Lyra Starter Game

Lyra es un juego completo construido por Epic para demostrar buenas prácticas. Muestra cómo construir un shooter usando Game Features, Enhanced Input, GAS y Modular Gameplay. PGX es infraestructura -- provee los sistemas que se sitúan bajo la arquitectura específica del juego. Donde Lyra demuestra "así se construye un juego", PGX provee "estos son los cimientos reutilizables sobre los que lo construyes".

Los dos son complementarios. Podrías construir jugabilidad modular estilo Lyra sobre los sistemas de PGX. PGX gestiona guardado/carga, gestión de audio, pantallas de carga y máquinas de estado para que el código de tu juego pueda centrarse en lo que hace único a tu proyecto.

### vs. Game Feature Plugins (GFP)

El sistema de Game Feature Plugins de Unreal provee modularidad a nivel de contenido -- activar y desactivar características de jugabilidad en runtime. PGX provee modularidad a nivel de sistemas -- plugins de infraestructura independientes que cualquier característica puede consumir. Se complementan. Los sistemas de PGX pueden activarse vía GFP, y el contenido de GFP puede consumir las APIs de PGX mediante Blueprint Libraries o subsistemas C++.

### vs. Frameworks Internos a Medida

La mayoría de estudios construyen su propio framework incrementalmente a lo largo de varios títulos publicados. El sistema de guardado del proyecto uno se copia al proyecto dos. El wrapper de audio del proyecto dos se adapta para el proyecto tres. Tras cinco proyectos, el estudio tiene un framework -- pero sin consistencia, sin documentación y sin patrones forzados.

PGX provee esa sabiduría acumulada desde el primer día, con la consistencia de la que los frameworks internos suelen carecer porque "lo documentaremos después de publicar" y "lo limpiaremos en el próximo proyecto".

### vs. Plugins del Marketplace

Los plugins individuales del marketplace resuelven problemas individuales. Consigues un plugin de guardado, un plugin de audio, un plugin de pantalla de carga. Cada uno tiene convenciones de nombres distintas, mecanismos de configuración distintos, enfoques de integración con el editor distintos y estilos de documentación distintos. Combinar cinco plugins del marketplace significa aprender cinco flujos de trabajo distintos.

PGX es un solo framework. Cada sistema sigue los mismos patrones, las mismas convenciones de nombres, el mismo mecanismo de configuración (Data Assets) y el mismo enfoque de integración con el editor. Aprender un sistema te enseña todos.

---

## Escalar la Arquitectura

### Añadir un Nuevo Sistema

Añadir un nuevo sistema L2 significa:
1. Crear un plugin con módulos Runtime (y opcionalmente Editor)
2. Añadir la única dependencia de L1
3. Implementar los 15 entregables
4. Registrar en el manifest del workspace

Los plugins existentes no cambian. El grafo de build gana un nuevo radio. Los tiempos de compilación aumentan linealmente con el tamaño del nuevo módulo, no con el tamaño total del framework.

### Quitar un Sistema

Quitar un plugin L2 significa:
1. Borrar la carpeta del plugin
2. Quitarlo del manifest del workspace

Nada más cambia. Ningún otro plugin lo referenciaba. Ningún otro archivo de build lo incluía. La topología estrella garantiza una eliminación limpia.

Cualquier suscripción del message bus que apuntara a los canales del sistema eliminado simplemente deja de recibir mensajes. Cualquier nodo Blueprint del sistema eliminado se mostrará como no resuelto en los Blueprints que lo usaban, lo que el motor marca en tiempo de compilación. El fallo es ruidoso y localizado, no silencioso y en cascada.

### Escalar a Más Desarrolladores

Los patrones de PGX están diseñados para eliminar la sobrecarga de coordinación. Dos desarrolladores pueden trabajar en dos sistemas L2 distintos simultáneamente sin conflictos de merge, porque:
- Cada sistema vive en su propia carpeta de plugin (aislamiento de archivos)
- Cada sistema depende solo de L1 (aislamiento de dependencias)
- Cada sistema tiene su propia categoría de log, namespace de tags y prefijo de comando de consola (aislamiento de nombres)

Un equipo de diez puede tener diez desarrolladores construyendo diez sistemas en paralelo, haciendo merge sin conflictos, compilando de forma independiente.

### Soporte Multi-Versión del Motor

PGX usa una estrategia de ramas para el soporte de versiones del motor:
- `main` apunta a la versión de motor en desarrollo activo
- `ue/5.6` congela el snapshot actual al adoptar una nueva versión del motor
- Los tags de release codifican tanto la versión del framework como la del motor: `v0.4.0-ue5.6`

Esta estrategia permite a los estudios quedarse en una versión estable del motor mientras el desarrollo de PGX avanza, y luego actualizar a su propio ritmo.
