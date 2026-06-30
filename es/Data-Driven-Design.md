# Diseño Data-Driven -- "La Caja y las Formas"

> PGX v0.4.0 | 58 Tipos de Data Asset | Usable con Cero Conocimiento Previo | Divulgación Progresiva

---

## El Problema

¿Dónde configuras el intervalo de auto-guardado del sistema de guardado en tu proyecto?

Si la respuesta es "revisa el constructor de C++", tienes un problema de código. Si la respuesta es "revisa el archivo ini", tienes un problema de despliegue. Si la respuesta es "revisa el valor por defecto del Blueprint", tienes un problema de descubribilidad. Si la respuesta es "revisa los Developer Settings", tienes un problema de consistencia. Si la respuesta es "depende de a qué sistema le preguntes", tienes un problema de arquitectura.

La mayoría de proyectos de Unreal Engine dispersan la configuración entre cinco o seis mecanismos distintos. Los constructores de C++ guardan valores por defecto. Los archivos INI sobrescriben algunos. Los Developer Settings sobrescriben otros. Los valores por defecto de la clase Blueprint sobrescriben aún más. Algunos sistemas usan una combinación. El resultado: cuando un diseñador pregunta "¿dónde cambio X?", la respuesta honesta es "depende".

PGX elimina esa ambigüedad con una sola regla: **el Data Asset siempre es la caja.**

---

## La Metáfora: La Caja y las Formas

Imagina un juguete de preescolar -- una caja con agujeros de formas en la parte superior y una colección de formas de madera. Un triángulo va en el agujero del triángulo. Un círculo va en el agujero del círculo. El niño no necesita entender geometría ni manufactura. Coge la forma, encuentra el agujero donde encaja, y la empuja.

La configuración de PGX funciona de la misma manera.

El **Data Asset** es la caja. Tiene ranuras -- propiedades tipadas que aceptan valores específicos. El desarrollador no necesita entender cómo procesa internamente el sistema de guardado los intervalos de auto-guardado. Simplemente abre el Save Config Data Asset, encuentra la propiedad "Auto-Save Interval", escribe un número, y guarda.

La **clase** es la forma. Cuando el desarrollador quiere comportamiento personalizado, crea su propia clase (una clase Blueprint o una clase C++) y le dice al Data Asset "usa esta en lugar de la predeterminada". La clase personalizada encaja en la misma ranura. El sistema la trata de la misma manera. Sin recableado, sin cambios de configuración, sin cirugía de código.

Esta es la filosofía de diseño que impulsa cada decisión de configuración en PGX:

**El desarrollador no piensa en abstracción. Simplemente pone la pieza en el agujero.**

---

## Dos Contextos para los Data Assets

PGX usa Data Assets para dos propósitos distintos:

### Config Data Assets -- Ajustes del Sistema

Cada sistema de PGX tiene un Config Data Asset que controla su comportamiento. El sistema Save tiene un Save Config. El sistema Audio tiene un Audio Config. El sistema PSO tiene un PSO Config.

Los Config Data Assets responden a la pregunta: "¿Cómo debe comportarse este sistema?"

Ejemplos:
- Intervalo de auto-guardado, número máximo de slots, ajustes de compresión (Save)
- Número de canales, reglas de validación de transiciones, visualización de debug (GameFlow)
- Límite de concurrencia, tamaño de lote, prioridad de precalentamiento (PSO)
- Volumen por defecto, curvas de ducking, ajustes HDR (Audio)

Hay exactamente un Config DA por sistema. El desarrollador lo asigna en **Project Settings > PGX** -- una ranura por sistema, una asignación, resolución determinista. Sin ambigüedad sobre qué asset está activo. Sin registro manual, sin cambios de código, sin entradas ini.

### Object Data Assets -- Contenido del Juego

Más allá de la configuración, PGX usa Data Assets para definir contenido del juego. Estos no son ajustes del sistema -- son los bloques de construcción del propio juego.

Ejemplos:
- Definiciones de audio: perfiles de sonido, pistas musicales, cadenas de diálogo
- Definiciones de construcción: qué componentes y propiedades debe tener un actor
- Perfiles de plataforma: niveles de capacidad de hardware y restricciones de presupuesto

Los Object Data Assets responden a la pregunta: "¿Qué cosas existen en mi juego?"

Se aplica el mismo flujo: crear el asset en el Content Browser, rellenar propiedades, listo. El sistema Data Registry los descubre en tiempo de ejecución para consultas bajo demanda.

---

## El Flujo de Trabajo de Tres Pasos del Desarrollador

Cada sistema de PGX sigue el mismo flujo de trabajo. Sin excepciones.

```
    +-----------------------------------+
    |  PASO 1: Crear Data Asset         |
    |                                   |
    |  Clic derecho en Content Browser  |
    |  --> sección PGX                  |
    |  --> Elegir sistema                |
    |  --> Elegir tipo de asset          |
    +-----------------------------------+
                    |
                    v
    +-----------------------------------+
    |  PASO 2: Rellenar Propiedades     |
    |                                   |
    |  Abrir el asset                   |
    |  El panel Details muestra props   |
    |  Las esenciales visibles por      |
    |    defecto                        |
    |  Las avanzadas bajo desplegable   |
    +-----------------------------------+
                    |
                    v
    +-----------------------------------+
    |  PASO 3: Asignar en Settings      |
    |                                   |
    |  Project Settings > PGX           |
    |  Arrastra el asset a la ranura    |
    |    de config del sistema          |
    |  Una ranura por sistema --        |
    |    determinista, explicito        |
    |  Sin cambios de codigo            |
    |  Sin entradas en archivos ini     |
    +-----------------------------------+
```

Ese es el flujo de trabajo completo. Un desarrollador que nunca ha leído una línea de la documentación de PGX puede crear un sistema de guardado funcional haciendo clic derecho en el Content Browser, eligiendo el asset Save Config, rellenando tres propiedades, y asignándolo en Project Settings.

---

## Resolución de Configuración: Settings-First

¿Cómo encuentra el sistema el Data Asset? A través de **Project Settings**.

Cada sistema de PGX tiene una ranura de configuración dedicada en **Project Settings > PGX**. El desarrollador crea un Config Data Asset y lo asigna a la ranura correspondiente. En la inicialización, el subsistema lee su configuración desde el asset asignado. Una ranura, un asset, una única fuente de verdad -- determinista y explícito.

Esto significa:
- **Sin ambigüedad.** El desarrollador controla exactamente qué asset usa cada sistema.
- **Sin código de registro.** No llamas a "RegisterConfig" en ningún sitio.
- **Sin referencias ini.** No añades una ruta a ningún archivo de configuración.
- **Sin lógica de arranque.** No sobrescribes ninguna función de inicialización.
- **Asignar una vez, listo.** El sistema lee desde Project Settings en el arranque.

Si no hay ningún asset asignado, el sistema opera con valores por defecto sensatos. Nunca se obliga al desarrollador a crear configuración antes de tener un sistema funcionando.

El panel **Config Dashboard** ofrece una vista visual general de las 11 ranuras de configuración de sistema, mostrando qué sistemas tienen un asset asignado y cuáles funcionan con valores por defecto.

---

## Divulgación Progresiva

Un Save Config Data Asset tiene más de 20 propiedades configurables: intervalo de auto-guardado, número máximo de slots, algoritmo de compresión, validación de checksum, cadena de migración de versiones, etiquetas de separación de dominio, y más.

Mostrar las 20 propiedades a un desarrollador que solo quiere configurar un guardado/carga básico es una UX hostil. Es el equivalente a abrir Photoshop por primera vez y que te reciban todas las barras de herramientas, paletas y paneles a la vez.

PGX usa el mismo patrón de divulgación progresiva que Epic aplica a Actors, Components, y cada clase base en Unreal Engine: la sección **Advanced Display**.

### Lo que Ve el Desarrollador por Defecto

Cuando un desarrollador abre un Save Config Data Asset, ve 3-5 propiedades esenciales:

- Directorio de guardado
- Número máximo de slots de guardado
- Auto-guardado habilitado (sí/no)

Estas son las propiedades necesarias para un sistema de guardado funcional. Nada más.

### Lo que Ve el Desarrollador al Expandir "Advanced"

Hacer clic en el desplegable "Advanced" (el mismo patrón de UI usado en todo el Unreal Editor) revela las propiedades restantes:

- Ajustes de compresión
- Validación de checksum
- Cadena de migración de versiones
- Etiquetas de separación de dominio
- Ajustes de E/S asíncrona
- Metadatos de slots

### La Regla de Clasificación

Cada propiedad de cada Config Data Asset se clasifica en una de tres categorías:

1. **Visible**: El Data Asset no funcionará sin que esta propiedad esté configurada. Siempre se muestra.
2. **Advanced**: Tiene un valor por defecto sensato que funciona para la mayoría de proyectos. Oculta bajo el desplegable Advanced.
3. **Never Hide**: Parece que debería ser avanzada, pero ocultarla causa bugs silenciosos. Siempre visible a pesar de parecer no esencial.

Esta clasificación se documenta por propiedad con razonamiento explícito. La intención se preserva incluso cuando el autor original no está disponible para explicarla.

El resultado: **un desarrollador junior rellena 3 campos y tiene un sistema de guardado funcional. Un desarrollador senior expande "Advanced" y tiene control total sobre más de 20 parámetros. El mismo asset, dos experiencias, cero compromisos.**

---

## Patrón de Sobrescritura de Clase

PGX ofrece implementaciones por defecto para cada sistema. Pero los proyectos reales necesitan comportamiento personalizado. El sistema de guardado necesita serialización específica del proyecto. El sistema de audio necesita transiciones musicales específicas del juego. El sistema de game flow necesita reglas de validación específicas de los niveles.

El Patrón de Sobrescritura de Clase resuelve esto sin requerir que los desarrolladores entiendan los internos de PGX.

### Los Dos Mecanismos

PGX ofrece dos formas de especificar una clase personalizada, porque los desarrolladores de Blueprint y los de C++ tienen flujos de trabajo distintos:

**Para desarrolladores de Blueprint:**

```
    1. Abrir el Config Data Asset
    2. Encontrar la casilla "Use Custom Blueprint"
    3. Marcarla
    4. Arrastrar tu clase Blueprint a la ranura
```

**Para desarrolladores de C++:**

```
    1. Abrir el Config Data Asset
    2. Encontrar el desplegable "Class Override"
    3. Seleccionar tu clase C++ de la lista
       (el valor por defecto de PGX viene preseleccionado)
```

Ambos mecanismos producen el mismo resultado: el sistema usa la clase del desarrollador en lugar de la predeterminada de PGX.

### Sin Instancias Duplicadas

Un fallo común en los sistemas de sobrescritura de clase: la clase base crea una instancia, luego la sobrescritura crea otra instancia, y ahora existen dos instancias haciendo trabajo conflictivo.

PGX previene esto estructuralmente. Cuando se especifica una clase personalizada, la clase base lo detecta durante la inicialización y cede -- no crea su propia instancia. Siempre existe exactamente una instancia, ya sea la predeterminada o la sobrescrita.

### El Flujo de Sobrescritura

```
    Inicializacion del Sistema
           |
           v
    Hay una clase personalizada especificada en el Config DA?
           |
       +---+---+
       |       |
      Si       No
       |       |
       v       v
    Crear     Crear
    clase     clase
    custom    default
       |       |
       +---+---+
           |
           v
    Existe EXACTAMENTE UNA instancia
    El sistema continua normalmente
```

El desarrollador nunca ve este flujo. Simplemente especifica su clase en el Data Asset y todo funciona. El sistema se encarga del resto.

---

## Integración con el Content Browser

PGX se integra profundamente con el Content Browser de Unreal para que la creación de Data Assets se sienta nativa.

### Creación con Clic Derecho

Hacer clic derecho en el Content Browser muestra una sección PGX dedicada con los 58 tipos de Data Asset organizados por sistema. Cada sistema tiene su propia subsección con código de color:

```
    Content Browser > Clic Derecho > PGX

    +-- Save (Verde)
    |     +-- Save Config
    |     +-- Save Slot Definition
    |
    +-- Audio (Naranja)
    |     +-- Audio Config
    |     +-- Sound Definition
    |     +-- Music Config
    |     +-- Dialogue Chain
    |
    +-- GameFlow (Naranja)
    |     +-- GameFlow Config
    |     +-- Phase Definition
    |
    +-- PSO (Cian)
    |     +-- PSO Config
    |     +-- Pipeline Set
    |
    ... (13 sistemas, 58 tipos en total)
```

Cada tipo de asset tiene una factory dedicada, un icono único, y un color específico del sistema. Cuando aparece un nuevo asset Save Config en el Content Browser, es verde. Cuando aparece un PSO Config, es cian. Los desarrolladores pueden identificar visualmente a qué sistema pertenece un asset de un vistazo.

### Creación de Blueprint

Para sistemas con clases extensibles, el Content Browser también ofrece entradas de creación de Blueprint. Hacer clic derecho muestra opciones para crear un nuevo Blueprint derivado de las clases base de PGX:

```
    Content Browser > Clic Derecho > PGX Blueprints

    +-- Create Save Blueprint
    +-- Create Audio Blueprint
    +-- Create GameFlow Blueprint
    ...
```

Estos Blueprints vienen preconfigurados con la clase padre correcta, listos para que el desarrollador añada su lógica personalizada en el Event Graph.

---

## Usable con Cero Conocimiento Previo

La prueba de diseño de PGX es esta: **un desarrollador que nunca ha leído el código fuente de PGX debería poder crear un sistema funcional interactuando solo con el Unreal Editor.**

El desarrollador:
1. Hace clic derecho en el Content Browser y ve los tipos de asset de PGX.
2. Crea un Config Data Asset para el sistema que quiere.
3. Lo abre y ve propiedades etiquetadas, categorizadas, con tooltips.
4. Rellena las propiedades esenciales (3-5 campos).
5. Pulsa Play.

El sistema funciona. No se leyó ninguna documentación. No se escribió código. No se editó ningún archivo de configuración. La UI del editor hizo obvio el flujo de trabajo.

**Si un desarrollador nuevo necesita leer documentación para entender DÓNDE configurar algo, la UX ha fallado.** El editor debería hacerlo obvio.

Esto no significa que la documentación sea innecesaria. La documentación explica el *por qué* y el *cómo* en niveles más profundos. Pero el flujo de trabajo básico -- crear, configurar, usar -- debe ser descubrible solo a través del editor.

---

## Cómo se Conectan los Data Assets con el Runtime

Entender la conexión entre la configuración en tiempo de diseño y el comportamiento en runtime ayuda a explicar por qué los Data Assets son la abstracción correcta.

### Tiempo de Diseño

El desarrollador crea Data Assets en el editor. Estos assets se serializan y se almacenan como parte del contenido del proyecto. Participan en el cocinado, empaquetado y distribución como cualquier otro asset de Unreal.

### Tiempo de Inicialización

Cuando arranca el juego (o cuando el editor entra en Play-In-Editor), los sistemas de PGX se inicializan en un orden determinista. Cada sistema resuelve su Config DA desde Project Settings. Si hay un asset asignado, el sistema lee la configuración. Si no hay ningún asset asignado, se aplican los valores por defecto.

```
    Arranque del Motor
         |
         v
    +---[Profile]---+  Lee config de plataforma, fija presupuestos
         |
         v
    +---[GameFlow]--+  Lee config de flujo, fija estado inicial
         |
         v
    +---[Log]-------+  Lee config de log, fija verbosidad
         |
         v
    +---[Save]------+  Lee config de guardado, inicializa slots
         |
         v
    +---[PSO]-------+  Lee config de PSO, empieza precalentamiento
         |
         v
    ... (sistemas restantes)
```

### Runtime

Los sistemas usan la configuración leída en la inicialización. Algunas propiedades se pueden cambiar en runtime mediante comandos de consola o llamadas Blueprint, pero el Data Asset es la fuente autoritativa. Si el juego se reinicia, la configuración se recarga desde el Data Asset.

---

## Config DA vs. Developer Settings vs. Archivos INI

¿Por qué Data Assets y no los otros mecanismos de configuración de UE5?

| Mecanismo | Posición de PGX | Razón |
|-----------|-------------|--------|
| **Data Assets** | Método de configuración primario | Descubrible en el Content Browser, propiedades tipadas, soporta sobrescrituras por nivel, serializado con el contenido del proyecto, visible en el panel Details del editor. Asignado a sistemas mediante ranuras de Project Settings. |
| **Developer Settings** | Usado para preferencias solo-editor y asignación de ranura de config | Estados de pines, alternancias de visibilidad del inspector (por desarrollador), y asignaciones de ranura de config de PGX (por proyecto) |
| **Archivos INI** | No usado para configuración de PGX | No descubrible en el editor, sin validación tipada, conflictos de fusión en control de versiones, sintaxis distinta al resto de flujos de trabajo de UE5 |
| **Constructores C++** | No usado para configuración | Requiere recompilación para cambiar, no visible para no programadores, disperso por el código |
| **Valores por Defecto de Blueprint** | No usado para config de sistema | Apropiado para objetos de gameplay, no para configuración a nivel de sistema que debería estar basada en assets |

El principio: **la configuración debe ser visible en la misma herramienta que el desarrollador ya usa (el Unreal Editor), en el mismo formato que ya entiende (edición de propiedades), usando el mismo flujo de trabajo que ya conoce (crear asset, rellenar propiedades).**

---

## Los 58 Tipos de Data Asset

A través de 13 sistemas de producción, PGX define 58 tipos de Data Asset. Algunos sistemas tienen uno (solo un Config DA). Otros tienen varios (Audio tiene definiciones de sonido, configuraciones de música, cadenas de diálogo, y más).

Cada tipo de Data Asset sigue las mismas reglas:
- Creado a través del Content Browser con una factory dedicada
- Código de color por sistema
- Propiedades organizadas con divulgación progresiva
- Tooltips en cada propiedad
- Resuelto desde Project Settings (para Config DAs) o consultable a través del Data Registry (para Object DAs)

La consistencia significa que aprender el flujo de trabajo de un sistema te enseña todos los demás. El Save Config DA y el Audio Config DA se ven distintos en sus propiedades, pero se comportan de forma idéntica en cómo los creas, configuras, descubres y sobrescribes.

---

## Extensión Sin Modificación

El Patrón de Sobrescritura de Clase significa que los desarrolladores extienden PGX sin modificarlo. Esto es importante para el mantenimiento:

- **Las actualizaciones de PGX no sobrescriben tus personalizaciones.** Tus clases personalizadas viven en tu proyecto, no dentro de las carpetas del plugin PGX.
- **Los valores por defecto de PGX siempre funcionan.** Si eliminas la referencia a tu clase personalizada del Config DA, el sistema vuelve al valor por defecto de PGX. Sin estado roto.
- **Múltiples proyectos, configuraciones distintas.** La misma instalación de PGX soporta proyectos distintos apuntando los Config DAs a clases personalizadas distintas.

```
    Framework PGX (sin cambios)
         |
         +-- Proyecto A
         |     Config DA --> Clase Save Personalizada A
         |     Config DA --> Clase Audio Personalizada A
         |
         +-- Proyecto B
         |     Config DA --> Clase Save Personalizada B
         |     Config DA --> (usa el audio por defecto de PGX)
         |
         +-- Proyecto C
               Config DA --> (usa todos los valores por defecto de PGX)
```

Tres proyectos, una instalación de framework, cero modificaciones de código fuente.

---

## Lo que Esto Significa en la Práctica

Un ejemplo concreto. Quieres un sistema de guardado en tu proyecto.

**Sin PGX:** Creas una clase de gestor de guardado. Decides dónde vive la configuración (quizás una struct en el header, quizás un archivo ini, quizás una página de Developer Settings). Implementas la serialización. Implementas la gestión de slots. Implementas el auto-guardado. Creas una UI para la pantalla de guardado/carga. Esperas que tu enfoque sea compatible con sistemas futuros que construyas después.

**Con PGX:**
1. Clic derecho en el Content Browser. Selecciona "Save Config" bajo la sección PGX.
2. Abre el asset. Pon "Max Slots" a 5. Habilita el auto-guardado. Fija el intervalo a 60 segundos.
3. Pulsa Play.

El sistema de guardado funciona. Los slots se gestionan. El auto-guardado se dispara cada 60 segundos. El panel Save Inspector muestra el estado en vivo. Los comandos de consola te permiten depurar. Los nodos Blueprint te permiten disparar guardado/carga desde la lógica de gameplay.

¿Cuándo necesitas serialización personalizada? Crea un Blueprint (o clase C++) que extienda la clase base de guardado. Asígnala en el Config DA. Tu lógica personalizada se ejecuta donde antes lo hacía la predeterminada de PGX. Todo lo demás -- slots, auto-guardado, E/S asíncrona, compresión -- sigue funcionando.

**El framework proporciona la ingeniería. Tú proporcionas la lógica del juego. El Data Asset los conecta.**
