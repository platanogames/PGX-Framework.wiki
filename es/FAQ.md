# Preguntas Frecuentes

Preguntas habituales de evaluadores, usuarios potenciales y desarrolladores que se plantean PGX para sus proyectos.

---

## General

### ¿Qué es PGX, exactamente?

PGX (Professional Game Extensions) es un framework middleware modular en C++ para Unreal Engine 5. Proporciona la capa arquitectónica entre un proyecto UE5 puro y el código de tu juego — sistemas de guardado, gestión de audio, máquinas de estado de juego, pipelines de carga, perfilado de plataforma y más. No es una plantilla de juego, ni un kit de inicio, ni una herramienta de scripting visual. Es infraestructura de producción.

### ¿Cómo se compara PGX con Lyra?

Lyra es un sample de juego completo — un shooter jugable que demuestra los patrones recomendados de Epic para framework de jugabilidad, input, habilidades y gestión de experiencias. PGX es middleware — una capa arquitectónica reutilizable que proporciona los sistemas fundamentales sobre los que Lyra se construye. El Message Bus de PGX está inspirado en el patrón de mensajería de Lyra; el sistema de Audio de PGX está validado contra la arquitectura de audio de Lyra. Podrías construir un juego estilo Lyra sobre PGX, o usar los sistemas de PGX junto al framework de jugabilidad de Lyra. Sirven propósitos distintos en capas distintas del stack.

### ¿Cómo se compara PGX con otros plugins de UE5?

La mayoría de plugins de UE5 resuelven un problema: un plugin de guardado, un plugin de audio, un plugin de inventario. PGX es un framework coherente donde todos los sistemas comparten la misma arquitectura, los mismos patrones de configuración, las mismas convenciones de herramientas de editor y el mismo modelo de comunicación. El valor no está en ningún sistema individual — está en la consistencia y la interoperabilidad entre todos ellos.

### ¿Para quién es PGX?

PGX está diseñado para tres públicos. **Desarrolladores en solitario** que quieren la arquitectura de un estudio profesional desde el primer día. **Equipos** que necesitan una base compartida para que cada ingeniero siga los mismos patrones y convenciones. **Estudios** que quieren una inversión reutilizable que se traslade a múltiples proyectos y versiones del motor.

---

## Arquitectura

### ¿Puedo usar solo algunos plugins?

Sí. La topología estrella garantiza que cada plugin de característica depende solo del core runtime, nunca de otros plugins de característica. Puedes quitar cualquier plugin sin afectar al resto del framework. Las únicas excepciones son tres dependencias documentadas entre los plugins Loading, PSO y GameFlow, que son críticas en orden de carga y están validadas.

### ¿Cómo se comunican los sistemas de PGX?

Mediante un modelo de tres buses. El **Message Bus** gestiona notificaciones uno-a-muchos (p. ej. "un nivel terminó de cargar — al que le interese, aquí están los datos"). El **Event Handler** resuelve peticiones de comportamiento uno-a-uno (p. ej. "algo disparó un evento de daño — ¿quién lo gestiona y qué ocurre?"). El **Data Registry** provee estado compartido persistente. Ningún sistema importa nunca a otro directamente.

### ¿Qué es el Class Override Pattern?

Todo sistema de PGX que puede extenderse provee un mecanismo para que los desarrolladores especifiquen su propia clase personalizada que reemplace la de PGX por defecto. La clase base del framework detecta el override y se aparta automáticamente — solo se crea una instancia. Desde Blueprint, activas una casilla y arrastras tu clase. Desde C++, eliges de un desplegable. El resultado es el mismo: tu clase se ejecuta en lugar de la por defecto, sin riesgo de instancias duplicadas.

### ¿Cómo funciona el orden de inicialización?

Los subsistemas de PGX se inicializan en una secuencia determinista: Profile (detección de plataforma), GameFlow (máquina de estados), Log (observabilidad), Save (persistencia), PSO (precalentamiento de pipeline), Widget, Audio (gestión de sonido), Registry (almacén de datos), Message (bus pub/sub), EventHandler (resolución de comportamiento). Este orden está documentado, forzado y diseñado para que cada sistema pueda confiar en los que se inicializan antes que él.

---

## Desarrollo

### ¿Blueprint o C++?

Ambos, por diseño. Más de 170 nodos Blueprint cubren toda la superficie de la API, organizados con divulgación progresiva — los nodos de uso diario son prominentes, los avanzados y de depuración están en subcategorías. Los desarrolladores de C++ acceden a la misma API sin la sobrecarga de Blueprint. 10 clases base son completamente subclasables desde Blueprint con 79 eventos sobrescribibles. El framework no obliga a elegir — soporta ambos flujos por igual.

### ¿Cómo configuro un sistema de PGX?

Crea un Config Data Asset en el Content Browser, rellena propiedades en el panel de Detalles, y asígnalo al slot de config del sistema en **Project Settings > PGX**. Cada sistema tiene un slot — un asset, una única fuente de verdad, resolución determinista. No hay código que escribir, ni archivo de configuración que editar, ni ambigüedad sobre qué asset está activo. Las propiedades simples son visibles por defecto; las avanzadas aparecen en secciones expandibles. Un desarrollador que nunca haya leído la documentación de PGX debería poder configurar un sistema siguiendo la UI del editor.

### ¿Puedo extender los sistemas de PGX?

Cada sistema está diseñado para extenderse a múltiples niveles. Los Config Data Assets aceptan clases personalizadas vía el Class Override Pattern. Los eventos Blueprint son sobrescribibles. Los Construction Data Assets son subclasables para campos específicos del proyecto. El Data Registry acepta cualquier tipo de Data Asset. Los renderers de dominio del sistema Log son subclasables desde Blueprint. La extensión es una preocupación de primera clase, no una ocurrencia tardía.

### ¿Qué significa "data-driven" en la práctica?

Significa sin valores hardcodeados. Número de slots de guardado, capas de mezcla de audio, tiempos de pantalla de carga, políticas de precalentamiento de PSO, presupuestos de plataforma — todo se configura mediante Data Assets. Cambias el comportamiento editando assets en el editor, no modificando código fuente. Esto también significa que puedes tener configuraciones distintas para plataformas distintas, build targets distintos o modos de juego distintos, todo sin recompilar.

---

## Integración del Editor

### ¿Qué paneles de editor provee PGX?

PGX incluye 25 paneles acoplables (NomadTabs) que cubren inspección de sistemas, testing, documentación y productividad. Paneles clave incluyen el System Observer (estado de subsistemas en vivo), Test Dashboard (ejecutor de tests automatizados), Log Viewer (renderizado polimórfico por dominio) e inspectores por sistema para Save, GameFlow, PSO, Audio y más. Cada panel sigue el mismo lenguaje de diseño visual con layout, código de color y patrones de interacción consistentes.

### ¿Cómo se integra PGX con el Content Browser?

PGX añade 58 entradas de Data Asset y 23 entradas de Blueprint al menú "Add New" del Content Browser, organizadas por sistema con código de color distintivo. Cada tipo de asset tiene una factory dedicada con valores por defecto correctos. Una extensión personalizada del Content Browser añade iconos y categorización específicos por sistema.

### ¿Son personalizables las herramientas de editor?

Editor Settings provee toggles de pin por panel (mostrar u ocultar botones de acceso rápido en la barra), y la barra integra un submenú para todas las herramientas de PGX. Los paneles en sí están construidos sobre un sistema de tokens visuales compartido, así que cualquier estudio puede modificar el lenguaje de diseño ajustando los valores de los tokens.

---

## Plataforma y Rendimiento

### ¿Y el rendimiento?

PGX envuelve sistemas de UE5; nunca los reemplaza. Las llamadas de audio van al sistema de audio del motor. Las operaciones de guardado usan la serialización de UE. El precalentamiento de PSO usa la caché de pipeline del RHI. El framework añade una sobrecarga organizativa (dispatch de subsistemas, búsquedas de tags, enrutado de mensajes) que es insignificante comparada con las operaciones del motor en sí. Los datos de perfilado están disponibles mediante el sistema de observabilidad MGOS y comandos de consola por sistema.

### ¿Soporta PGX configuración específica por plataforma?

Sí. El sistema Profile (v2.0) provee un asset de configuración de plataforma donde defines presupuestos por plataforma para cada sistema. Si una plataforma portátil tiene un límite de 32 sonidos concurrentes, el sistema de Audio lo aplica. Si una plataforma móvil tiene un número reducido de slots de guardado, el sistema de Save lo respeta. Los 13 sistemas implementados leen y aplican presupuestos de plataforma desde la misma fuente de configuración.

### ¿Soporta PGX multijugador?

La base lo soporta. Las clases base incluyen filtrado por rol de red para inyección de componentes. El sistema de Save puede particionar datos por jugador. Los canales de GameFlow pueden rastrear estado por jugador. El Message Bus está diseñado para broadcast local y en red. Un plugin dedicado de replicación multijugador está planificado pero aún no implementado.

### ¿Qué versiones de Unreal Engine se soportan?

PGX apunta actualmente a Unreal Engine 5.6.1. La estrategia multi-motor usa ramas (se congela un snapshot al adoptar una nueva versión del motor) y tags de release que codifican tanto la versión de PGX como la del motor. Las actualizaciones del motor se publican bajo la misma licencia Apache-2.0.

---

## Calidad y Madurez

### ¿Cómo de maduro es esto?

13 sistemas están implementados y compilados. 957 avisos de análisis estático se han corregido en dos rondas de remediación. 22 paneles de editor se han auditado por calidad de UX. Un simulation harness completo prueba aproximadamente 160 llamadas a la API en todos los sistemas, cubriendo en torno al 90% de la superficie del framework. El framework está en desarrollo activo con adiciones de características regulares, pero los sistemas implementados son estables y con calidad de producción.

### ¿Hay documentación?

Más de 90 archivos de documentación, incluidos 21 documentos de arquitectura, 20+ guías de uso, 9+ guías de testing y 13 guías de extensión. 18 tutoriales interactivos están disponibles en inglés y español. Cada sistema tiene un documento de arquitectura completo que explica las decisiones de diseño, una guía de uso con ejemplos prácticos, una guía de testing para verificación y una guía de extensión para personalización. Esta wiki provee contexto adicional sobre licencia, estadísticas y preguntas comunes.

### ¿Cómo se mantiene la calidad del código?

Mediante múltiples capas. Reglas de ingeniería (que cubren disciplina de UE5, seguridad del ciclo de vida de delegates, integridad del sistema de build y más) se aplican durante el desarrollo. Una configuración de clang-tidy con 30 checks corre por plugin. Una doctrina de auditoría cubre 13 reglas de calidad de código que el análisis estático no puede detectar. 22 auditorías de panel verifican la calidad de UX del editor. El simulation harness valida el comportamiento en runtime de todos los sistemas.

### ¿Cuál es la historia del testing?

Cada sistema provee una utilidad de test con funciones de test estandarizadas. El panel Test Dashboard ejecuta todos los tests con resultados codificados por color. El Simulation Harness inyecta datos realistas en los 13 sistemas para testing de integración y evaluación. Los comandos de consola proveen inspección en runtime. El panel System Observer provee estado en vivo de todos los subsistemas durante sesiones PIE.

---

## Acceso y Licencia

### ¿Cómo consigo PGX?

PGX es open source. Clona el repositorio público de GitHub — código fuente completo, documentación y herramientas, sin invitación ni solicitud de licencia. Servicios de pago opcionales (soporte, consultoría, formación) están disponibles a través de Platano Games en [www.platanogames.es](https://www.platanogames.es).

### ¿PGX es gratis?

Sí — para todos, incluido el uso comercial. PGX está bajo Apache-2.0: sin cuota, sin regalías, sin reparto de ingresos. Ver la página [Licencia y Distribución](Licensing-and-Distribution) para los términos.

### ¿Puedo evaluar PGX antes de comprometerme?

Sí — clona el repositorio público y lee cada línea. El código completo, la documentación, las estadísticas y esta wiki son abiertos. No hay nada a lo que comprometerse: Apache-2.0 te deja usarlo libremente.

### ¿Qué pasa si el desarrollo de PGX se detiene?

Apache-2.0 es perpetua e irrevocable — el código es tuyo para usar, forkear y mantener pase lo que pase. La arquitectura de PGX (topología estrella, data-driven, basada en mensajes) significa que puedes extenderlo y mantenerlo de forma independiente si hace falta.

---

## Detalles Técnicos

### ¿Por qué GameplayTags en lugar de enums?

Los GameplayTags proveen identificadores jerárquicos, data-driven y consultables en runtime que funcionan a través de las fronteras de los plugins sin crear dependencias en tiempo de compilación. PGX usa más de 180 tags con un modelo de propiedad por rama que previene colisiones de nombres. Los tags pueden extenderse por los desarrolladores sin modificar el código del framework.

### ¿Por qué Data Assets en lugar de archivos de configuración?

Los Data Assets se integran de forma nativa con el Editor de Unreal — aparecen en el Content Browser, tienen edición en el panel de Detalles, soportan referencias de assets, funcionan con control de versiones y pueden versionarse. Los archivos de configuración (INI, JSON, XML) requieren parsers personalizados, editores personalizados y serialización manual. Los Data Assets son la solución nativa de UE5.

### ¿Por qué un message bus en lugar de referencias directas?

Las referencias directas entre sistemas crean acoplamiento en tiempo de compilación que viola la topología estrella. Si el sistema de Audio necesita saber cuándo carga un nivel, se suscribe a un mensaje — no importa el sistema de Loading. Esto significa que cualquiera de los dos sistemas puede quitarse sin afectar al otro. El message bus añade una sobrecarga de enrutado medida en microsegundos; el beneficio arquitectónico se mide en meses de mantenimiento ahorrados.
