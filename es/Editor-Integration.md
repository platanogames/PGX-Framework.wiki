# Integración con el Editor -- 25 Paneles, Un Framework

## El Problema

La mayoría de los frameworks de UE5 son invisibles. Los añades a tu proyecto, escribes C++, compilas,
y depuras a través de mensajes de log y breakpoints. No hay forma de responder preguntas
básicas sin leer código:

- "¿Está inicializado el sistema de guardado?"
- "¿Qué estado de game flow está activo ahora mismo?"
- "¿Cuántos shaders ha compilado PSO?"
- "¿Qué Data Assets descubrió el registry?"
- "¿Qué mensajes se difundieron en los últimos 10 segundos?"

Cada respuesta requiere añadir una sentencia de log, recompilar, ejecutar el juego, y
leer la salida. Multiplica esto por 13 subsistemas y un diseñador que no escribe C++,
y tienes un problema de productividad que ninguna cantidad de documentación resuelve.

PGX adopta el enfoque opuesto: cada sistema viene con su propio panel de editor acoplable,
integración con el Content Browser, atajos de barra de herramientas, y comandos de consola. Puedes
inspeccionar, configurar y depurar todo el framework sin abrir un archivo fuente.

---

## Los 25 NomadTabs

PGX registra 25 paneles de editor acoplables (NomadTabs) que se pueden abrir desde la
barra de herramientas, fijar al layout, y organizar junto a tu viewport y el panel
Details.

### Paneles de Infraestructura (5)

| Panel              | Propósito                                              |
|--------------------|------------------------------------------------------|
| Hub                | Dashboard central con tarjetas para todos los sistemas |
| System Observer    | Estados de subsistema en vivo, indicadores de salud, sparklines |
| Config Dashboard   | Todos los Config Data Assets agrupados por sistema             |
| Test Dashboard     | Ejecuta tests de sistema, resultados pasa/falla con código de color |
| Platform Health    | Estado de cumplimiento de presupuesto de plataforma entre sistemas |

### Paneles Inspector de Sistema (10)

| Panel              | Sistema         | Contenido Clave                            |
|--------------------|----------------|----------------------------------------|
| Profile Inspector  | Profile v2.0   | Modelo de 5 capas, resolución de plataforma     |
| GameFlow Inspector | GameFlow v1.0  | 8 canales, tags actuales, historial      |
| Log Inspector      | Log v3.0       | Sinks activos, visor de traza polimórfico |
| Save Inspector     | Save v1.0      | Slots, contextos, dominios, auto-guardado     |
| PSO Inspector      | PSO v2.0       | Estado de compilación, progreso, contextos     |
| Loading Inspector  | Loading v1.0   | Estado de pantalla, progreso, perfiles      |
| LevelFlow Inspector| LevelFlow v1.0 | Transiciones, sub-niveles, cargas pendientes  |
| Audio Inspector    | Audio v1.1     | Canales, backends, pool, estado de música  |
| Message Inspector  | Message v1.0   | Canales activos, oyentes, historial    |
| Event Debugger     | EventHandler   | Navegador de handlers, telemetría, blackbox   |

### Paneles de Datos (2)

| Panel                  | Propósito                                         |
|------------------------|-------------------------------------------------|
| Data Registry Browser  | Todas las bases de datos con entradas, búsqueda, filtro       |
| Registry Validation    | Validación de 18 reglas, 3 paneles de incidencias, auto-fix    |

### Paneles de Herramientas (6)

| Panel              | Herramienta                | Propósito                            |
|--------------------|---------------------|------------------------------------|
| Docs Viewer        | Documentation v1.1  | Renderizador nativo de Markdown en Slate     |
| Version Control    | Version Control v1.0| Integración con control de versiones        |
| Simulation Harness | Sim Harness v2.0    | Entorno de pruebas de inyección profunda    |
| Visual Showcase    | Visual Construction | Galería de design tokens + widgets   |
| Scaffold           | Scaffold v0.2       | Asistente de configuración automatizada de proyecto      |

---

## El Hub: Todo de un Vistazo

El Hub es la pantalla de inicio del framework. Muestra 12 tarjetas, una por sistema u
herramienta principal, organizadas en una cuadrícula:

```
+-----------------------------------------------------------------------+
|  PGX FRAMEWORK HUB                                                    |
|                                                                       |
|  +----------------+  +----------------+  +----------------+           |
|  |  PROFILE       |  |  GAMEFLOW      |  |  SAVE          |          |
|  |  v2.0          |  |  v1.0          |  |  v1.0          |          |
|  |  Config        |  |  8 canales     |  |  Multi-slot    |          |
|  |  por plataforma|  |  Dirigido por  |  |  Basado en     |          |
|  |                |  |  tags          |  |  dominio       |          |
|  |  [Abrir]       |  |  [Abrir]       |  |  [Abrir]       |          |
|  +----------------+  +----------------+  +----------------+           |
|                                                                       |
|  +----------------+  +----------------+  +----------------+           |
|  |  PSO           |  |  AUDIO         |  |  LOADING       |          |
|  |  v2.0          |  |  v1.1          |  |  v1.0          |          |
|  |  Pipeline de   |  |  Backend dual  |  |  6 estados     |          |
|  |  precalent.    |  |  Pool de sonido|  |  Determinista  |          |
|  |  [Abrir]       |  |  [Abrir]       |  |  [Abrir]       |          |
|  +----------------+  +----------------+  +----------------+           |
|                                                                       |
|  +----------------+  +----------------+  +----------------+           |
|  |  DATA REGISTRY |  |  EVENT HANDLER |  |  MESSAGE       |          |
|  |  v2.0          |  |  v1.0          |  |  v1.0          |          |
|  |  Catalogo      |  |  Resolucion de |  |  Bus de        |          |
|  |  DataTable-    |  |  comportamiento|  |  mensajes      |          |
|  |  first         |  |                |  |  pub/sub       |          |
|  |  [Abrir]       |  |  [Abrir]       |  |  [Abrir]       |          |
|  +----------------+  +----------------+  +----------------+           |
|                                                                       |
|  +----------------+  +----------------+                               |
|  |  SIM HARNESS   |  |  SCAFFOLD      |                              |
|  |  PSPH v2.0     |  |  v0.2.0        |                              |
|  |  Entorno de    |  |  Andamiaje de  |                              |
|  |  inyeccion     |  |  proyecto      |                              |
|  |  profunda      |  |                |                              |
|  |  [Abrir]       |  |  [Abrir]       |                              |
|  +----------------+  +----------------+                               |
+-----------------------------------------------------------------------+
```

Cada tarjeta muestra el nombre del sistema, la versión, una breve descripción, y un botón que
abre el panel inspector correspondiente. Las tarjetas tienen código de color por sistema (ver la
sección Convenciones de Color más abajo).

El Hub es el punto de partida recomendado para desarrolladores nuevos en el framework.

---

## System Observer: Dashboard en Vivo

El System Observer es un panel de monitorización en tiempo real que muestra el estado de cada
subsistema activo en una única vista desplazable:

```
+-----------------------------------------------------------------------+
|  SYSTEM OBSERVER                                          [Actualizar]|
|                                                                       |
|  PROFILE            Activo   | Objetivos: 3 | Violaciones presup.: 0 |
|  |||||||||||||||     ~~~~~~~~~ sparkline: uso de presupuesto en el tiempo |
|                                                                       |
|  GAMEFLOW           Activo   | Canales: 8 | Transiciones: 47         |
|  |||||||||||||||     ~~~~~~~~~ sparkline: tasa de transicion           |
|                                                                       |
|  LOG                Activo   | Sinks: 3 | Entradas: 12.847           |
|  |||||||||||||||                                                      |
|                                                                       |
|  SAVE               Activo   | Slots: 4 | Ultimo guardado: hace 2m   |
|  |||||||||||||||                                                      |
|                                                                       |
|  PSO                Completo | Compilados: 120/120 | Tiempo: 2,3s     |
|  |||||||||||||||     ~~~~~~~~~ sparkline: throughput de compilacion   |
|                                                                       |
|  AUDIO              Activo   | Reproduciendo: 7 | Pool: 12/64        |
|  |||||||||||||||                                                      |
|                                                                       |
|  DATA REGISTRY      Activo   | Bases de datos: 5 | Entradas: 234     |
|  |||||||||||||||                                                      |
|                                                                       |
|  MESSAGE            Activo   | Canales: 8 | Oyentes: 23              |
|  |||||||||||||||                                                      |
|                                                                       |
|  EVENT HANDLER      Activo   | Handlers: 15 | Cache: 8/128           |
|  |||||||||||||||     ~~~~~~~~~ sparkline: tasa de ejecucion           |
|                                                                       |
|  MGOS               Activo   | Pasadas GC: 34 | Rastreados: 1.247    |
|  |||||||||||||||     ~~~~~~~~~ sparkline: tasa de asignacion memoria  |
+-----------------------------------------------------------------------+
```

Los indicadores de salud usan puntos con código de color (verde/amarillo/rojo) según
umbrales configurables. Los gráficos sparkline muestran tendencias de los últimos 60 segundos. El panel
se autorefresca según un intervalo de sondeo configurable.

---

## Integración con el Content Browser

PGX inyecta una sección dedicada "PGX FRAMEWORK" en el menú "Add New" del clic derecho del
Content Browser y en el desplegable del botón Add. Esta sección contiene 58
tipos de Data Asset organizados por sistema:

```
Content Browser > Clic derecho > PGX FRAMEWORK
|
+-- Save
|   +-- Save Config
|   +-- Save Slot Template
|   +-- ...
|
+-- GameFlow
|   +-- GameFlow Config
|   +-- Flow Rules Config
|   +-- ...
|
+-- Audio
|   +-- Audio Config
|   +-- Sound Definition
|   +-- Music Playlist
|   +-- Dialogue Config
|   +-- Channel Config
|   +-- Mix Preset
|   +-- Audio Settings
|
+-- PSO
|   +-- PSO Warm-Up Config
|   +-- PSO Settings
|
+-- Loading
|   +-- Loading Config
|   +-- Loading Profile
|
+-- LevelFlow
|   +-- LevelFlow Config
|
+-- Data Registry
|   +-- Registry Definition
|   +-- PGX DataTable
|
+-- Construction
|   +-- Actor Construction
|   +-- Pawn Construction
|   +-- Character Construction
|   +-- HUD Construction
|   +-- Widget Construction
|   +-- GameMode Construction
|   +-- GameState Construction
|   +-- PlayerState Construction
|
+-- ... (sistemas restantes)
```

Cada entrada tiene código de color por sistema. Los colores coinciden en todo el editor --
miniaturas del Content Browser, iconos de la barra de herramientas, tarjetas del Hub, y barras de acento de
los paneles inspector usan todos el mismo color de sistema. Cuando ves cian, sabes que es
Data Registry. Cuando ves magenta, sabes que es Loading.

Seleccionar una entrada crea el Data Asset correspondiente en la carpeta actual y
lo abre en el panel Details. Sin asistente, sin diálogo, sin paso de configuración.

---

## Barra de Herramientas: 28 Iconos, Acceso Rápido, Menú de Herramientas

PGX añade una sección a la barra de herramientas principal de UE5 con tres componentes:

### 1. Barra de Acceso Rápido (25 Pines)

Cada inspector de sistema se puede fijar a la barra de herramientas para acceso con un clic. El
desarrollador alterna los pines a través de Editor Settings. Cuando se fija, el icono SVG del sistema
aparece en la barra de herramientas. Hacer clic lo abre (o le da foco) al panel correspondiente.

```
Barra de herramientas:  [PGX v] [Hub] [Profile] [Save] [Audio] [PSO] [Registry] [Observer] ...
                    |
                    +-- iconos fijados (configurable por desarrollador)
```

### 2. Submenú de Herramientas

El desplegable "PGX" ofrece acceso a todos los paneles, organizados por categoría:

```
PGX v
+-- Hub
+-- System Observer
+-- -----------------
+-- Profile Inspector
+-- GameFlow Inspector
+-- Log Inspector
+-- Save Inspector
+-- PSO Inspector
+-- Audio Inspector
+-- Loading Inspector
+-- LevelFlow Inspector
+-- -----------------
+-- Message Inspector
+-- Event Debugger
+-- Data Registry Browser
+-- Config Dashboard
+-- Registry Validation
+-- -----------------
+-- Test Dashboard
+-- Platform Health
+-- Simulation Harness
+-- Visual Showcase
+-- Scaffold
+-- Docs Viewer
+-- Version Control
```

### 3. Iconos SVG Personalizados

PGX incluye 28 iconos SVG personalizados, uno por sistema y herramienta. Estos iconos están diseñados
en tamaños de 20x20 y 40x40 píxeles para pantallas estándar y de alta densidad. Aparecen en:

- La barra de acceso rápido de la barra de herramientas
- Las miniaturas de assets del Content Browser
- Las tarjetas del Hub
- Las barras de título de los paneles inspector
- El submenú de Herramientas

Cada icono sigue un lenguaje de diseño consistente: siluetas de un solo color sobre
fondos transparentes, optimizadas para legibilidad a tamaños pequeños.

---

## Sistema de Construcción Visual

Los 25 paneles comparten un lenguaje visual consistente impuesto por un sistema de design tokens.
En lugar de que cada autor de panel elija sus propias fuentes, colores, espaciado, y estilos
de widget, cada decisión visual está centralizada:

### Design Tokens

Un único archivo fuente de verdad define todas las constantes visuales:

```
Fuentes:
  Title       14pt Bold
  Header      11pt Bold
  Body        10pt Regular
  Small       8pt Regular
  Monospace   9pt Mono

Colores (por sistema):
  Profile     (255, 193,   7)   Amarillo
  GameFlow    (255, 152,   0)   Naranja
  Save        ( 76, 175,  80)   Verde
  PSO         (  0, 188, 212)   Cian
  Loading     (233,  30,  99)   Magenta
  Audio       (255, 152,   0)   Naranja
  Registry    (  0, 204, 255)   Cian
  MGOS        (127,   0, 255)   Purpura
  Construction(  0, 128, 128)   Teal
  ...

Colores Semanticos:
  Success     Verde
  Warning     Ambar
  Error       Rojo
  Info        Azul
  Muted       Gris
```

### Widgets Atómicos

11 componentes de widget reutilizables imponen consistencia entre paneles:

| Widget           | Propósito                                              |
|------------------|------------------------------------------------------|
| Accent Bar       | Borde izquierdo coloreado que identifica el sistema           |
| Panel Header     | Título + versión + icono de sistema, layout estandarizado   |
| Section Divider  | Línea horizontal etiquetada entre secciones de contenido     |
| Footer Bar       | Texto de estado + timestamp al pie de cada panel  |
| KPI Chip         | Pequeña insignia coloreada que muestra una métrica clave             |
| Status Badge     | Indicador de estado (Activo/Inactivo/Error) con color   |
| Empty State      | Marcador de posición cuando no hay datos disponibles            |
| Table Row        | Fila estandarizada para vistas de lista                          |
| Sparkline        | Gráfico de tendencia inline para datos de series temporales            |
| Health Dots      | Indicadores de punto con código de color para la salud del sistema |
| Graph Legend      | Leyenda etiquetada para widgets de sparkline y gráficos       |

Estos widgets se usan más de 167 veces a través de los 25 paneles. Un autor de panel compone
su layout a partir de estos bloques de construcción, y el sistema de tokens garantiza que un
"Section Divider" en el Save Inspector se vea idéntico a uno en el Audio Inspector.

### Dogmas de Diseño UX

El sistema visual se rige por 10 dogmas de diseño (D1-D10) que sirven como ley
de diseño permanente:

| ID  | Dogma                                                        |
|-----|--------------------------------------------------------------|
| D1  | Cada panel tiene exactamente una accent bar en su color de sistema   |
| D2  | Los headers usan el widget Panel Header estándar                 |
| D3  | Los cortes de sección usan Section Divider, nunca líneas manuales       |
| D4  | Los valores KPI usan KPI Chip, nunca texto plano       |
| D5  | Los colores de sistema vienen de tokens, nunca hardcodeados        |
| D6  | Las fuentes vienen de tokens, nunca de valores por defecto de la plataforma         |
| D7  | Los estados vacíos usan el widget Empty State con texto de orientación   |
| D8  | Los footers muestran el timestamp de última actualización vía Footer Bar           |
| D9  | Las tablas usan Table Row para altura y padding de fila consistentes   |
| D10 | Los sparklines comparten el mismo token de altura y ajustes de renderizado        |

---

## Comandos de Consola

Cada sistema registra comandos de consola durante la inicialización. Estos ofrecen
acceso basado en texto a la misma información mostrada en los paneles inspector, útil para
pruebas automatizadas, depuración remota, y pipelines de CI/CD.

```
PROFILE
  pgx.profile.status          Resumen de presupuesto y plataforma activa
  pgx.profile.layers          Muestra el perfil resuelto de 5 capas

GAMEFLOW
  pgx.gameflow.state          Tag actual por canal
  pgx.gameflow.history        Transiciones de estado recientes
  pgx.gameflow.channels       Lista los 8 canales con sus valores actuales

SAVE
  pgx.save.status             Slots activos, contextos, ultima operacion
  pgx.save.slots              Lista todos los slots de guardado con metadatos

PSO
  pgx.pso.status               Estado de compilacion y progreso
  pgx.pso.contexts             Contextos de precache activos

AUDIO
  pgx.audio.status              Backend, sonidos activos, uso del pool
  pgx.audio.channels            Volumenes de canal y estados de silencio

LOADING
  pgx.loading.status            Estado de pantalla actual y progreso

LEVELFLOW
  pgx.levelflow.status          Transiciones activas y cargas pendientes

DATA REGISTRY
  pgx.registry.list             Todas las bases de datos con numero de entradas
  pgx.registry.stats            Estadisticas detalladas por base de datos
  pgx.registry.export           Exporta metadatos de base de datos como JSON
  pgx.registry.validate         Ejecuta la suite de validacion de 18 reglas

MESSAGE
  pgx.message.status            Numero de canales, numero de oyentes, tamano de historial
  pgx.message.channels          Canales activos con numero de oyentes
  pgx.message.history           Registro de broadcast de mensajes recientes

EVENT HANDLER
  pgx.event.status              Handlers registrados, uso de cache
  pgx.event.list                Todos los tags de evento registrados con sus clases
  pgx.event.telemetry           Estadisticas de ejecucion por tag
  pgx.event.blackbox            Registros de ejecucion recientes
  pgx.event.report              Exporta un reporte completo en markdown

MGOS
  pgx.mgos.status                Resumen de rastreo de GC
  pgx.mgos.profile               Perfil de asignacion de memoria
```

La convención de nomenclatura es siempre `pgx.{sistema}.{comando}`. Si conoces el nombre
del sistema, puedes adivinar el comando.

---

## Detalle de Paneles Inspector Por Sistema

| Sistema       | Datos en Vivo                        | Controles             | Gráficos              |
|--------------|----------------------------------|-----------------------|----------------------|
| Profile      | 5 capas, plataforma, presupuestos      | Simular plataforma    | Uso de presupuesto         |
| GameFlow     | 8 tags de canal, número de transiciones | Revertir estado         | Tasa de transición      |
| Log          | Sinks, entradas, verbosidad        | Filtrar, exportar     | --                   |
| Save         | Slots, contextos, dominios         | Forzar guardado/carga      | --                   |
| PSO          | Estado, progreso, contextos        | Pausar/reanudar           | Progreso de compilación |
| Loading      | Estado de pantalla, progreso           | Forzar mostrar/ocultar      | Progreso + PSO       |
| LevelFlow    | Transiciones, sub-niveles          | Cancelar transición       | --                   |
| Audio        | Canales, pool, estado de música       | Reproducir/detener prueba       | --                   |
| Message      | Canales, oyentes, historial     | Difundir prueba       | --                   |
| EventHandler | Handlers, telemetría, blackbox    | Ejecutar prueba         | Tiempo de ejecución |
| Registry     | Bases de datos, entradas, cache    | Invalidar cache     | --                   |
| MGOS         | Pasadas GC, objetos rastreados           | Forzar GC             | Memoria + tasa de GC |

---

## Convenciones de Color

Cada sistema tiene un color asignado que aparece de forma consistente en todas las
superficies del editor:

| Sistema          | Color   | Usado En                                       |
|-----------------|---------|-----------------------------------------------|
| Profile         | Amarillo  | Accent bar, miniatura CB, tarjeta Hub, icono      |
| GameFlow        | Naranja  | Accent bar, miniatura CB, tarjeta Hub, icono      |
| Save            | Verde   | Accent bar, miniatura CB, tarjeta Hub, icono      |
| PSO             | Cian    | Accent bar, miniatura CB, tarjeta Hub, icono      |
| Loading         | Magenta | Accent bar, miniatura CB, tarjeta Hub, icono      |
| Audio           | Naranja  | Accent bar, miniatura CB, tarjeta Hub, icono      |
| Data Registry   | Cian    | Accent bar, miniatura CB, tarjeta Hub, icono      |
| Construction    | Teal    | Accent bar, miniatura CB, tarjeta Hub, icono      |
| MGOS            | Púrpura  | Accent bar, miniatura CB, tarjeta Hub, icono      |
| Config Dashboard| Verde   | Accent bar, tarjeta Hub                          |
| Scaffold        | Ámbar   | Accent bar, miniatura CB, tarjeta Hub, icono      |

El color se define una vez en el sistema de design tokens y se deriva en todas partes.
Ningún panel, ninguna factory, ningún icono de barra de herramientas hardcodea un valor de color.

---

## El Test Dashboard

El Test Dashboard ofrece una vista centralizada de la salud del framework:

```
+-----------------------------------------------------------------------+
|  PGX TEST DASHBOARD                                                   |
|                                                                       |
|  Sistema         | Tests | Pasados| Fallidos| Estado                  |
|  ----------------+-------+--------+--------+--------                  |
|  Profile         |   7   |   7    |   0    |  PASS                   |
|  GameFlow        |   7   |   7    |   0    |  PASS                   |
|  Save            |   7   |   7    |   0    |  PASS                   |
|  PSO             |   7   |   7    |   0    |  PASS                   |
|  Audio           |   7   |   7    |   0    |  PASS                   |
|  Loading         |   7   |   7    |   0    |  PASS                   |
|  LevelFlow       |   7   |   7    |   0    |  PASS                   |
|  Data Registry   |   7   |   7    |   0    |  PASS                   |
|  Message         |   7   |   7    |   0    |  PASS                   |
|  EventHandler    |   7   |   7    |   0    |  PASS                   |
|  MGOS            |   7   |   7    |   0    |  PASS                   |
|                                                                       |
|  [Ejecutar Todos]  [Ejecutar Seleccionados]  [Exportar Reporte]      |
+-----------------------------------------------------------------------+
```

El Test Utility de cada sistema ofrece 7 funciones de test estándar. El dashboard
recopila los resultados y los muestra con indicadores de estado con código de color. Los tests fallidos
muestran detalles del error en línea. Los resultados se pueden exportar como un reporte markdown.

---

## El Simulation Harness (PSPH)

El Simulation Harness es una herramienta de testing de inyección profunda que rellena todo el
framework con datos sintéticos:

- **Demo Mode**: crea 20 Data Assets de ejemplo en 7 categorías, rellenando el
  Content Browser con un proyecto de ejemplo funcional. Útil para onboarding y
  evaluación.

- **Harness Mode**: inyecta datos en vivo en los 13 subsistemas -- slots de guardado, historial
  de game flow, contextos de PSO, entradas de registry, broadcasts de mensajes, ejecuciones
  de event handler. Cubre aproximadamente el 90% de la superficie de la API en runtime (~160 llamadas).

- **Live Simulation**: un ticker que ejercita continuamente las APIs de los subsistemas, produciendo
  un flujo de datos realista a través de los tres buses de comunicación. Útil para pruebas de
  estrés de paneles inspector y para observar interacciones entre sistemas.

---

## La Herramienta Scaffold

La herramienta Scaffold automatiza la configuración de proyectos para nuevos proyectos basados en PGX:

1. **Selección de Plantilla**: elige entre 4 plantillas integradas (mínima, estándar,
   completa, personalizada) que determinan qué plugins y configuraciones se crean.

2. **Configuración**: fija valores específicos del proyecto -- nombre del proyecto, plataformas objetivo,
   feature flags. La herramienta valida la configuración contra los presupuestos de Profile.

3. **Revisión y Ejecución del Plan**: ve exactamente qué se va a crear (carpetas, Data
   Assets, configuraciones) antes de ejecutar. Todas las operaciones se envuelven en una
   transacción con soporte de deshacer. Un audit trail en JSON registra cada acción.

---

## Conclusiones Clave

1. **Cada sistema es observable.** 25 paneles acoplables, más de 40 comandos de consola, dashboards
   en vivo. Nunca necesitas añadir una sentencia de log para entender el estado del sistema.

2. **El Content Browser es el punto de entrada.** 58 tipos de Data Asset organizados por sistema,
   con código de color, un clic para crear. Sin asistentes, sin diálogos.

3. **La consistencia visual está impuesta.** Un sistema de design tokens y 11 widgets atómicos
   garantizan que los 25 paneles parezcan pertenecer al mismo framework. Diez
   dogmas de diseño previenen la deriva visual.

4. **La barra de herramientas es personalizable.** 25 atajos fijables, 28 iconos SVG personalizados, un
   submenú de herramientas con todo. Cada desarrollador configura su propia barra de acceso rápido.

5. **El testing está integrado.** El Test Dashboard ejecuta todos los tests de sistema desde un panel.
   El Simulation Harness rellena todo el framework con datos sintéticos para
   testing de integración. La herramienta Registry Validation ejecuta 18 reglas con auto-fix.

6. **Los colores tienen significado.** El color de cada sistema es consistente en cada
   superficie del editor -- Content Browser, barra de herramientas, Hub, inspector, accent bars. La
   identificación visual es instantánea.
