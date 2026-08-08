# Matriz pública de plugins

| Capa | Plugins | Responsabilidad |
|---|---|---|
| Fundación | `PGXCore` | Contratos, configuración, registros, mensajes, gestores, diagnóstico y primitivas de editor |
| Tiempo de ejecución | `PGXAudio` | Reproducción, canales, motores internos, reutilización de instancias y mezcla |
| Tiempo de ejecución | `PGXGameFlow` | Máquina de estados con Gameplay Tags |
| Tiempo de ejecución | `PGXLoading` | Presentación de carga, flujo de niveles, streaming y progreso |
| Tiempo de ejecución | `PGXMGOS` | Observación de GC y salud de clases |
| Tiempo de ejecución | `PGXPSO` | Precalentamiento de PSO y activación contextual |
| Tiempo de ejecución | `PGXSave` | Slots, serialización, proveedores, copias de seguridad y migraciones |
| Editor | `PGXEditorTools`, `PGXDocs`, `PGXScaffold`, `PGXTutorials`, `PGXVersionControl` | Inspección, documentación y flujos de autoría |

Total: 12 plugins y 23 módulos. La tabla describe responsabilidades, no una
garantía de madurez o estabilidad de API.
