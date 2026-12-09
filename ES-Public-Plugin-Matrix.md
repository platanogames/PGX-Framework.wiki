<!-- PGX-WIKI-ES/1 source=es/Public-Plugin-Matrix.md source-sha256=546cdb0cd2e7ae8f3f029371c4ce3a50ac99ab16bc2c5bbd9944eb6a543dfede body-sha256=d0ff955f99546063cdcce2519762d12c26dd990a568b97aecb10e6e2b3de52a6 -->
# Matriz pública de plugins

[English](Public-Plugin-Matrix)

La versión preliminar `v0.1.1` contiene **26 plugins y 48 módulos**.

| Madurez | Plugins |
|---|---|
| Fundación | PGXCore |
| Sistemas preliminares consolidados | PGXAudio, PGXGameFlow, PGXLoading, PGXMGOS, PGXPSO, PGXSave |
| Versiones funcionales | PGXAbility, PGXCrafting, PGXInput, PGXInteraction, PGXInventory, PGXSpawn, PGXTrade |
| Versiones estructuradas | PGXAI, PGXCamera, PGXColony, PGXEnvironment, PGXUI, PGXVehicles |
| Herramientas de editor y verificación | PGXDocs, PGXEditorTools, PGXScaffold, PGXSimHarness, PGXTutorials, PGXVersionControl |

La presencia de un plugin no implica que todas sus funciones previstas estén
implementadas. Consulta [Plugins preliminares](ES-Early-Preview-Plugins) para los
límites concretos.

Online, Multiplayer, Materials, VFX, Animation y Cinematic quedan fuera de la
API pública y del límite de soporte de esta instantánea.

<!-- pgx-docs:directory -->
## Guías por plugin

Las 26 fichas tienen diagrama dentro del artículo y fuente editable. Elige el plugin por su responsabilidad.

| Plugin | Qué aporta |
|---|---|
| [PGXAI](ES-Plugin-PGXAI) | Registro de agentes de juego y ejecución y consulta de Behavior Trees. |
| [PGXAbility](ES-Plugin-PGXAbility) | Fachadas experimentales para habilidades, atributos y efectos del Gameplay Ability System. |
| [PGXAudio](ES-Audio-System) | Reproducción, canales, música, diálogo, mezcla y reutilización de reproductores. |
| [PGXCamera](ES-Plugin-PGXCamera) | Gestión del modo de cámara y su configuración. |
| [PGXColony](ES-Plugin-PGXColony) | Registro de supervivientes, identificadores, configuración y etiquetas. |
| [PGXCore](ES-Core-Foundation) | Contratos compartidos: configuración, registro, mensajes, manejadores de eventos y observabilidad. |
| [PGXCrafting](ES-Plugin-PGXCrafting) | Registro de recetas, validación, simulación y ciclo de trabajos. |
| [PGXDocs](ES-Documentation-Viewer) | Registro de documentación, Markdown, búsqueda, enlaces y visor del editor. |
| [PGXEditorTools](ES-Editor-Tools) | Centro de inspectores y herramientas de los sistemas seleccionados. |
| [PGXEnvironment](ES-Plugin-PGXEnvironment) | Zonas, semillas definidas por el proyecto, umbrales, severidad y modificadores. |
| [PGXGameFlow](ES-GameFlow-System) | Estados por canal y Gameplay Tag, reglas de transición e historial. |
| [PGXInput](ES-Plugin-PGXInput) | Contextos de Enhanced Input, prioridades, exclusividad y búfer de entradas. |
| [PGXInteraction](ES-Plugin-PGXInteraction) | Registro explícito y selección de objetivos, indicaciones y ciclo de acciones. |
| [PGXInventory](ES-Plugin-PGXInventory) | Añadir, retirar, apilar y transferir objetos con límites de peso y slots. |
| [PGXLoading](ES-Loading-System) | Presentación de carga, streaming y seguimiento de progreso. |
| [PGXMGOS](ES-MGOS-System) | Observación de la recolección de basura, instantáneas y líneas base por clase. |
| [PGXPSO](ES-PSO-System) | Precalentamiento de PSO por contexto, lotes y eliminación de duplicados. |
| [PGXSave](ES-Save-System) | Slots y dominios de guardado, serialización, copias de seguridad y proveedores de almacenamiento. |
| [PGXScaffold](ES-Project-Scaffold) | Plantillas y planes de creación con validación, ejecución y reversión. |
| [PGXSimHarness](ES-Simulation-Harness) | Población de demos y verificación desde el editor, incluida la cobertura parcial o ausente. |
| [PGXSpawn](ES-Plugin-PGXSpawn) | Creación y pooling de actores, solicitudes, presupuestos y contabilidad de oleadas. |
| [PGXTrade](ES-Plugin-PGXTrade) | Ofertas, reputación, promesas y registro de transacciones. |
| [PGXTutorials](ES-Plugin-PGXTutorials) | Centro de tutoriales, indicaciones y acciones guiadas dentro del editor. |
| [PGXUI](ES-Plugin-PGXUI) | Estado de la pila de pantallas, notificaciones y pool de widgets. |
| [PGXVehicles](ES-Plugin-PGXVehicles) | Registro y estado de vehículos: reclamar, aparcar, repostar y reparar. |
| [PGXVersionControl](ES-Version-Control) | Changelists, validaciones e inspección sobre el control de versiones de Unreal. |
<!-- /pgx-docs:directory -->
