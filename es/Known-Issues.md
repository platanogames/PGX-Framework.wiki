# Problemas conocidos

- El árbol exportado de 26 plugins superó las recompilaciones limpias de Editor
  y Game y la ejecución documentada de Automation. Las compilaciones enfocadas y
  las comprobaciones estáticas aportan evidencia más limitada.
- No se garantizan objetivos empaquetados, otras plataformas ni subconjuntos
  arbitrarios.
- Camera solo ofrece estado de modo/configuración.
- UI no crea ni presenta widgets UMG automáticamente.
- Input no incluye reasignación de controles ni detección automática.
- Interaction requiere registro explícito de targets.
- Inventory no incluye persistencia, replicación, equipo ni coordinación global.
- Ability es experimental; el proyecto conserva la configuración de ActorInfo y
  replicación de GAS.
- AI no es todavía un sistema completo de percepción, planificación o
  escuadrones.
- Colony no incluye simulación de asentamientos.
- Vehicles ofrece registro y estado, no física ni conducción.
- SimHarness reporta cobertura parcial o ausente; no prueba completitud.
- `LogRoundtrip` y `EnvironmentSmoke` de SimHarness indican N/A ambiental sin un
  mundo de juego activo; la compilación y la suite no demuestran cobertura en
  ejecución para esas rutas.
- Los puntos de entrada de Registry para 10k, 50k y 100k requieren Gameplay Tags
  proporcionados por el proyecto y rechazan crearlos durante la ejecución.

Online, Multiplayer, Materials, VFX, Animation y Cinematic quedan fuera de esta
instantánea pública.
