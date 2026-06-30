# Diseño de API Blueprint -- Divulgación Progresiva para Grafos de Nodos

## El Problema

Cuando un framework expone toda su superficie de C++ a Blueprints, el resultado es
predecible: cientos de nodos en la paleta, sin jerarquía clara, sin sentido de
prioridad. Un diseñador que busca "cómo reproduzco un sonido" se desplaza por 50 nodos
de audio que abarcan reproducción, mezcla, configuración de backend, gestión de pool, telemetría,
y snapshots de debug. Elige uno que parece correcto, lo cablea mal, y se pasa
una hora depurando lo que debería haber sido una tarea de dos minutos.

La "solución" típica es la documentación -- un PDF o página de wiki que dice "usa estos
3 nodos para tareas comunes". Pero la documentación es externa a la herramienta. El propio grafo
de nodos debería comunicar qué importa y qué es especializado.

Un segundo problema es estructural. En muchos frameworks, las funciones llamables desde Blueprint existen
tanto en la clase del subsistema como en una librería auxiliar. La misma operación aparece dos veces en
la paleta con firmas ligeramente distintas. ¿Cuál debería usar el diseñador? Nadie lo
sabe. Ambas funcionan. Ambas tienen diferencias sutiles en el manejo de errores.

PGX resuelve ambos problemas con un diseño de API uniforme que se aplica a cada sistema.

---

## La Estructura de 4 Niveles de Categoría

Cada sistema de PGX organiza sus nodos de Blueprint en exactamente cuatro categorías, usando
la jerarquía de categorías integrada de UE5. Las categorías aparecen en la paleta como
grupos colapsables, ordenados por especificidad:

```
PGX | Save                  <-- Core (3-4 nodos)
PGX | Save | Query          <-- Inspeccion de estado de solo lectura
PGX | Save | Advanced       <-- Operaciones batch, registro, cache
PGX | Save | Debug          <-- Telemetria, historial, snapshots
```

### Core (PGX|{Sistema})

Las 3-4 funciones que usas todos los días. Para Save, eso significa "guardar", "cargar" y "obtener
info del slot". Para Audio, eso significa "reproducir sonido", "detener sonido" y "fijar volumen". Para
el message bus, eso significa "broadcast" y "escuchar".

Un diseñador que nunca abre las otras tres categorías puede construir un juego completo.

### Query (PGX|{Sistema}|Query)

Getters de solo lectura que inspeccionan el estado del sistema sin cambiarlo. "¿Está el canal activo?"
"¿Cuántos oyentes hay?" "¿Cuál es el estado actual del game flow?" "¿Se está mostrando una
pantalla de carga?"

Estos nodos no tienen efectos secundarios. Son seguros de llamar desde cualquier contexto, cualquier tick,
cualquier hilo (donde aplique). Son la capa de diagnóstico que habilita la lógica de Blueprint dirigida por datos.

### Advanced (PGX|{Sistema}|Advanced)

Operaciones batch, registro manual, control de cache, y cambios de configuración.
"Registrar una tabla de handlers." "Invalidar la cache del registry." "Reingestar todas
las definiciones." "Ejecutar una secuencia de eventos."

Estos nodos existen para usuarios avanzados que necesitan control fino. Asumen que el
usuario entiende el modelo interno del sistema (bases de datos, caches, lifecycles de handlers).
No son peligrosos, pero no son autoexplicativos.

### Debug (PGX|{Sistema}|Debug)

Exportación de telemetría, historial de ejecución, registros de blackbox, y snapshots
estadísticos. "Obtener telemetría de handler." "Volcar blackbox a string." "Exportar
reporte." "Obtener estadísticas del sistema de mensajes."

Estos nodos son para desarrollo y profiling. Producen salida útil en el editor y
durante el playtesting. En builds de distribución, algunos de estos nodos pueden devolver
datos vacíos o compilarse fuera del build por completo.

### Resumen de Categorías Por Sistema

```
Sistema        | Core  | Query | Advanced | Debug | Total
---------------+-------+-------+----------+-------+------
Save           |   4   |   8   |    8     |   -   |  20+
GameFlow       |   3   |   4   |    5     |   3   |  15+
Audio          |   4   |   6   |    8     |   4   |  22+
PSO            |   3   |   5   |    4     |   3   |  15+
Loading        |   3   |   4   |    4     |   2   |  13+
LevelFlow      |   3   |   4   |    5     |   2   |  14+
Message        |   3   |   4   |    -     |   -   |   7+
EventHandler   |   2   |  10   |    9     |   6   |  27
Data Registry  |   3   |   7   |    1     |   2   |  13
---------------+-------+-------+----------+-------+------
Total          |  28+  |  52+  |   44+    |  22+  | 146+
```

El patrón escala. Cada sistema nuevo sigue la misma estructura. Un diseñador que
aprende los cuatro niveles para un sistema los entiende todos.

---

## Librería Única: Un Punto de Entrada Por Sistema

En PGX, cada sistema expone exactamente una Blueprint Function Library. Esa librería es
la única clase con funciones llamables desde Blueprint para ese sistema. La clase del
subsistema no tiene métodos visibles desde Blueprint.

```
                     +-------------------------+
                     |   Grafo de Blueprint     |
                     |                          |
                     |   [ Reproducir Sonido ]  |
                     |   [ Obtener Estado Flow ]|
                     |   [ Broadcast Message ]  |
                     +----------+--------------+
                                |
                                v
                     +-------------------------+
                     |   Blueprint Library      |  <-- unico punto de entrada
                     |   (funciones estaticas)  |
                     +----------+--------------+
                                |
                                v
                     +-------------------------+
                     |   Subsistema             |  <-- solo C++
                     |   (metodos de instancia) |
                     +-------------------------+
```

Por qué esto importa:

1. **Sin nodos duplicados.** El diseñador ve un nodo "Reproducir Sonido", no dos versiones
   con firmas distintas.

2. **Separación limpia.** El subsistema puede evolucionar su API interna (renombrar métodos,
   cambiar firmas, refactorizar internos) sin romper ningún grafo de Blueprint. La
   librería ofrece una superficie pública estable.

3. **Manejo de errores consistente.** Las funciones de la librería realizan comprobaciones de nulos, validación
   de world context, y comprobaciones de disponibilidad del subsistema antes de reenviar al
   subsistema. Cada nodo de Blueprint tiene las mismas garantías de seguridad.

4. **Limpieza de la paleta.** Solo una clase por sistema aparece en la lista de funciones.
   Sin confusión "NombreSubsistema" vs. "NombreLibreria".

---

## Pines de Struct Wildcard: Conecta Cualquier Dato Inline

Muchas operaciones de PGX aceptan un payload tipado -- una struct que contiene datos
específicos del evento. El message bus difunde payloads. El EventHandler pasa contexto y
payloads a los handlers. El reto: ¿cómo pasa un usuario de Blueprint una struct arbitraria
sin un nodo intermedio genérico de "crear struct"?

PGX usa el mecanismo Custom Thunk de UE5 para crear pines de struct wildcard:

```
+-----------------------+
| Execute Event         |
|                       |
|  Event Tag  o------   |      +------------------+
|  Instigator o------   |      | Make MyPayload   |
|  Payload    o<=========+=====>  Health: 100      |
|             (cambia   |      |  DamageType: Fire|
|              de forma |      +------------------+
|              segun el |
|              struct   |
|              conectado)|
+-----------------------+
```

Cuando el diseñador conecta un nodo "Make Struct" al pin Payload, el pin cambia de forma
para mostrar el tipo de esa struct. La conexión es type-safe -- el sistema receptor
extrae el payload usando el tipo esperado y obtiene un resultado nulo si los tipos no
coinciden en runtime.

Este es el mismo patrón de UX que Epic usa en su proyecto de ejemplo Lyra para el
sistema de mensajes de gameplay. PGX lo extiende con validación adicional y pistas
de tipo en tiempo de editor.

---

## Pines de Retorno Tipados: La Salida Coincide con Tu Selección

Cuando una función de Blueprint devuelve una referencia a un asset y el llamante especifica una
subclase, el pin de retorno debería reflejar esa subclase -- no el tipo base.

```
+--------------------------+
| Resolve Registry Asset   |
|                          |
|  Database Tag  o------   |
|  Item Tag      o------   |
|  Expected Class o------  |   <-- el usuario elige "WeaponDefinition"
|                          |
|  Return Value  o---------+-->  tipo del pin de salida: WeaponDefinition*
|  (auto-tipado)           |     (no DataAsset*, no Object*)
+--------------------------+
```

Sin esta característica, el diseñador necesitaría añadir un nodo Cast después de cada llamada de
resolución. Con ella, el pin de salida ya tiene el tipo correcto, y los nodos posteriores ven
las propiedades y funciones específicas de esa clase.

Esto usa los metadatos `DeterminesOutputType` de UE5, que le dicen al compilador de Blueprint
que infiera el tipo de retorno a partir de un parámetro de clase en el mismo nodo.

---

## Nodos Asíncronos: Operaciones Largas Sin Bloqueo

Algunas operaciones tardan varios frames -- guardados asíncronos, cargas asíncronas, peticiones de red.
PGX los expone como nodos de Blueprint latentes con múltiples pines de ejecución de salida:

```
+---------------------------+
| Quick Save Async          |
|                           |
|  Slot Name    o------     |
|                           |
|  On Completed o---------->  (se dispara cuando termina el guardado)
|  On Failed    o---------->  (se dispara en caso de error)
|                           |
|  Result       o-----------> Save Result Enum
+---------------------------+
```

Estos nodos aparecen en la paleta de Blueprint automáticamente (sin configuración especial). Usan
la infraestructura de async action de UE5 con gestión de lifecycle apropiada -- la acción
se destruye cuando el grafo se desactiva o el actor propietario se destruye.

El message bus también ofrece un nodo de oyente asíncrono:

```
+---------------------------+
| Listen For Messages       |
|                           |
|  Channel      o------     |
|  Payload Type o------     |  <-- opcional: filtra por tipo de struct
|  Match Type   o------     |  <-- matching exacto o parcial de tag
|                           |
|  On Message   o---------->  (se dispara cada vez que llega un mensaje)
|                           |
|  Channel      o----------->  FGameplayTag
|  Sender       o----------->  UObject*
|  Payload      o----------->  (wildcard tipado)
+---------------------------+
```

Este nodo permanece activo mientras el Blueprint esté vivo, disparando su pin de salida cada
vez que llega un mensaje coincidente en el canal especificado. Se desregistra
automáticamente cuando el actor o widget propietario se destruye.

---

## Divulgación Progresiva: La UX del DataAsset

El diseño de API de Blueprint va más allá de los nodos de función. Cada sistema de PGX se configura
a través de un Data Asset -- un único asset que el desarrollador crea en el Content Browser,
rellena en el panel Details, y olvida.

El propio panel Details usa divulgación progresiva:

```
+-------------------------------------------+
| PGX Audio Config                          |
|                                           |
| Master Volume      [====== 0.8 ========] |  <-- visible por defecto
| Music Volume       [====== 0.6 ========] |  <-- visible por defecto
| SFX Volume         [====== 1.0 ========] |  <-- visible por defecto
|                                           |
| v Advanced                                |  <-- colapsado por defecto
|   Max Concurrent Sounds    [ 32 ]         |
|   Pool Size                [ 64 ]         |
|   HRTF Enabled             [ x ]          |
|   Ducking Matrix           [...]          |
|   Backend Type             [Legacy  v]    |
|   Spatialization Plugin    [Default v]    |
|   ...18 propiedades mas...                |
+-------------------------------------------+
```

Cada tipo de Data Asset tiene de 2 a 5 propiedades esenciales visibles por defecto y de 10 a 30
propiedades avanzadas colapsadas bajo el desplegable "Advanced" de UE5. La clasificación
sigue una regla simple:

- **Visible**: el asset no funcionará correctamente sin que este valor esté fijado.
- **Advanced**: tiene un valor por defecto sensato que funciona para el 80% de los proyectos.
- **Never Hidden**: parece avanzada pero causa bugs silenciosos si se configura mal. Estas
  permanecen visibles a pesar de ser "avanzadas" por naturaleza. Dos ejemplos: la política de
  resolución de conflictos (el valor por defecto "gana el primero" pierde datos en silencio), y "esperar a PSO"
  (el valor por defecto false causa hitches de shaders).

---

## El Patrón de Sobrescritura de Clase

Cada sistema de PGX que soporta extensión ofrece una ranura para la clase personalizada del
desarrollador. El mecanismo varía según el contexto pero el modelo mental es siempre el mismo:

```
Para usuarios de Blueprint:
  1. Abrir el Config Data Asset
  2. Marcar "Use Custom Class"
  3. Arrastrar tu clase Blueprint a la ranura

Para usuarios de C++:
  1. Abrir el Config Data Asset
  2. Seleccionar tu clase C++ del desplegable

Resultado: PGX instancia TU clase en lugar de la predeterminada.
        Sin instancias duplicadas. Sin "dos sistemas corriendo".
```

Esto es crítico para la API de Blueprint porque significa que el diseñador nunca necesita
conocer los internos de PGX para extender el comportamiento. Crea su clase, sobrescribe las
funciones virtuales que le interesan (que aparecen como nodos "Event" en su grafo de
Blueprint), la asigna en el Data Asset, y el framework se encarga de la instanciación,
el lifecycle, y la limpieza.

---

## Principios de Diseño (Resumen)

| Principio                | Implementación                                |
|--------------------------|-----------------------------------------------|
| Divulgación progresiva   | Categorías de 4 niveles: Core < Query < Advanced < Debug |
| Punto de entrada único   | Una Library por sistema, cero UFUNCTION en el subsistema |
| Seguridad de tipos en grafos | Pines de struct wildcard, pines de retorno tipados |
| Operaciones no bloqueantes | Nodos asíncronos con pines de completado/fallo |
| Usable con cero conocimiento | Data Assets con valores por defecto visibles + avanzado colapsado |
| Extender sin internos | Ranuras de sobrescritura de clase en Config DAs |
| Consistente entre sistemas | Mismas 4 categorías, mismos patrones, misma UX |

---

## Conclusiones Clave

1. **Cuatro niveles resuelven el problema del muro de nodos.** Core para uso diario, Query para
   inspección, Advanced para usuarios avanzados, Debug para profiling. Un diseñador que solo
   usa nodos Core puede lanzar un juego.

2. **Una librería, una verdad.** La Blueprint Library es el único punto de entrada. El
   subsistema es solo C++. Sin nodos duplicados, sin confusión de firmas, superficie pública
   estable.

3. **Los pines wildcard eliminan el boilerplate.** Los pines de payload cambian de forma para coincidir con la
   struct conectada. Los retornos tipados eliminan los nodos cast. El grafo se mantiene limpio.

4. **Los Data Assets son la configuración universal.** Cada sistema se configura mediante el
   mismo patrón: crear asset, rellenar propiedades, lo avanzado queda colapsado. Sin código
   necesario para el 80% de la configuración.

5. **Más de 170 nodos, pero solo ves lo que necesitas.** El recuento total de nodos es alto, pero
   la estructura de 4 niveles significa que cualquier tarea dada presenta de 3 a 10 nodos relevantes, no 170.
