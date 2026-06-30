# PGX Framework — Professional Game Extensions para Unreal Engine 5

> **v0.4.0** | **UE 5.6.1** | **Apache-2.0** | **33 plugins (13 listos para producción + 19 en fase temprana)** | **1.300+ archivos de código**

> **Estado: Desarrollo Temprano (0.x).** PGX es open source y funcional, pero las APIs pueden cambiar entre versiones hasta la primera versión estable (1.0).

---

## ¿Qué es PGX?

**PGX (Professional Game Extensions)** es un framework modular en C++ para Unreal Engine 5 que proporciona una capa arquitectónica completa y lista para producción entre el UE5 puro y el código de tu juego.

PGX **no** es una plantilla de juego. Es **middleware** — una colección sistemática de subsistemas interconectados, cada uno envolviendo la facilidad correspondiente de UE5 con una fachada limpia, documentada y observable. Tú aportas el diseño del juego; PGX aporta los cimientos de ingeniería.

Todo proyecto de UE5 afronta los mismos retos arquitectónicos: sistemas de guardado con versionado y migración, gestión de audio con capas de mezcla y ducking, pantallas de carga que sobreviven a las transiciones de nivel, máquinas de estado de juego con reglas de validación, precalentamiento de pipeline state objects para eliminar tirones de shaders, gestión de perfiles de plataforma, observabilidad del recolector de basura. Los equipos reconstruyen esto desde cero en cada proyecto, gastando meses en infraestructura antes de escribir una sola línea de jugabilidad.

PGX lo resuelve proporcionando **implementaciones probadas en batalla** de estos sistemas comunes — todas siguiendo los mismos patrones, todas configurables mediante Data Assets, todas con herramientas de editor integradas.

---

## ¿Para quién es PGX?

| Público | Valor |
|---------|-------|
| **Desarrolladores en solitario** | La arquitectura de un estudio de 20 personas desde el primer día |
| **Equipos pequeños** | Base compartida — mismos patrones, mismas convenciones, mismas herramientas |
| **Estudios** | Inversión reutilizable que se traslada a cada proyecto |
| **Educadores** | Implementación de referencia completa de arquitectura UE5 profesional |

---

## Navegación rápida

### Arquitectura
- **[Vista General de Arquitectura](Architecture-Overview)** — Modelo de tres capas, topología estrella, los números
- **[Diseño Data-Driven](Data-Driven-Design)** — Config DAs, Object DAs, "la caja y las formas"
- **[Topología de Plugins](Plugin-Topology)** — Diagrama de topología estrella, reglas de dependencia
- **[Pipeline de Inicialización](Initialization-Pipeline)** — Secuencia de arranque determinista
- **[Comunicación entre Plugins](Cross-Plugin-Communication)** — Modelo de tres buses
- **[Diseño de la API Blueprint](Blueprint-API-Design)** — Categorías uniformes, divulgación progresiva
- **[Integración del Editor](Editor-Integration)** — 25 paneles, barra de herramientas, Content Browser

### Sistemas

Cada uno de los 13 sistemas listos para producción de PGX sigue la misma arquitectura probada con un conjunto consistente de entregables:

| Sistema | Versión | Foco |
|--------|---------|-------|
| [**Profile**](Profile-System) | v2.0 | Presupuestos por plataforma aplicados en 11 subsistemas |
| [**Log**](Log-System) | v3.0 | Observabilidad polimórfica con 13 renderers de dominio |
| [**Save**](Save-System) | v1.0 | Jerarquía contexto/dominio/slot con E/S asíncrona y cadenas de migración |
| [**GameFlow**](GameFlow-System) | v1.0 | Máquina de estados de 8 canales dirigida por GameplayTags |
| [**PSO**](PSO-System) | v2.0 | Pipeline de precompilación de shaders que elimina tirones en la primera carga |
| [**LevelFlow**](LevelFlow-System) | v1.0 | Pipeline determinista de transición de nivel de 6 estados |
| [**Loading**](Loading-System) | v1.0 | Overlays de carga persistentes con coordinación PSO |
| [**MGOS**](MGOS-System) | v1.0 | Observabilidad del recolector de basura con clasificación de comportamiento |
| [**Audio**](Audio-System) | v1.1 | Audio de doble backend con modelo de mezcla de 5 capas |
| [**Data Registry**](Data-Registry) | v2.0 | Registro de assets DataTable-first con búsquedas O(1) |
| [**Construction**](Construction-System) | v1.3 | 8 tipos de Data Asset para construcción de actores data-driven |
| [**Message**](Message-System) | v1.0 | Bus pub/sub tipado con canales por tag |
| [**Event Handler**](Event-Handler) | v1.0 | Resolución de comportamiento data-driven con telemetría |

### Herramientas
- **[Vista General](Tooling-Overview)** — 5 plugins de herramientas
- **[Editor Tools](Editor-Tools)** — Visual Construction System, NomadTabs, Hub
- **[Simulation Harness](Simulation-Harness)** — Inyección de 13 sistemas con ~160 llamadas a la API
- **[Project Scaffold](Project-Scaffold)** — Configuración de proyecto basada en plantillas
- **[Documentation Viewer](Documentation-Viewer)** — Renderizador nativo de Markdown en Slate
- **[Version Control](Version-Control)** — Integración del flujo de trabajo Git

### Ingeniería
- **[Aseguramiento de Calidad](Quality-Assurance)** — 957 avisos de análisis estático corregidos, 13 reglas de auditoría
- **[Visual Construction](Visual-Construction)** — Sistema de tokens de diseño con 11 widgets atómicos
- **[Arquitectura de GameplayTags](GameplayTag-Architecture)** — 180+ tags con propiedad por rama
- **[Integración L1](L1-Integration)** — 10 clases base conectadas a 13 subsistemas
- **[Presupuestos por Plataforma](Platform-Aware-Budgets)** — Aplicación entre subsistemas

### Referencia
- **[Glosario](Glossary)** — Términos y conceptos clave
- **[Estadísticas](Statistics)** — Números reales del código
- **[FAQ](FAQ)** — Preguntas frecuentes y comparativas
- **[Licencia y Distribución](Licensing-and-Distribution)** — Apache-2.0, open source

---

## Los Números

| Métrica | Valor |
|--------|-------|
| Plugins totales | **33** (13 listos para producción + 19 en fase temprana) |
| Archivos de código | **1.300+** |
| Sistemas listos para producción | **13** |
| Tipos de Data Asset | **58** |
| Paneles de editor (NomadTabs) | **25** |
| Comandos de consola | **95+** |
| Nodos Blueprint | **170+** |
| GameplayTags | **180+** |
| Funciones de test | **95+** |
| Iconos SVG personalizados | **28** |
| Archivos de documentación | **90+** |
| Avisos de análisis estático corregidos | **957** |

---

## Filosofía de Diseño

PGX sigue cinco principios fundamentales:

1. **UE5-First** — Nunca reinventar lo que Epic ya provee. Cada sistema envuelve y extiende la facilidad correspondiente de UE5.
2. **Data-Driven** — Toda la configuración mediante Data Assets. Sin valores hardcodeados. Sin recompilar para ajustar.
3. **Usable sin Conocimiento Previo** — Crea un asset, rellena propiedades, ten un sistema funcionando. La documentación es un extra, no un requisito.
4. **Observable** — Cada sistema tiene comandos de consola, paneles de editor y trazabilidad. Depura cualquier cosa en runtime sin cambios de código.
5. **Desacoplado** — Los sistemas se comunican por buses de mensajes, no por referencias directas. Quita cualquier plugin sin afectar a los demás.

---

*PGX Framework está desarrollado por [Platano Games](https://www.platanogames.es) y publicado como open source bajo la Apache License 2.0. Ver [Licencia y Distribución](Licensing-and-Distribution).*
