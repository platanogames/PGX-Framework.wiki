# Compilación y validación

## Evidencia verificada

- 26 plugins y 48 módulos en una constelación compatible.
- Unreal Engine 5.7.4, con objetivos Windows Development.
- Compilación limpia de Editor: 792/792 acciones superadas.
- Compilación limpia de Game: 414/414 acciones superadas.
- Automation de Editor: 242/242 pruebas superadas.
- Automation de Game: 115/115 pruebas superadas.
- `PGX.Demo`: 3/3 pruebas superadas.
- Comprobaciones de límite público y contenido prohibido.
- Validación de enlaces y navegación de la documentación.

## Límites ambientales y de rendimiento

`LogRoundtrip` y `EnvironmentSmoke` de SimHarness indican N/A ambiental en un
commandlet o contexto headless sin un mundo de juego activo. La compilación, el
enlazado y la suite superada no aportan cobertura en ejecución para esas rutas.

Los puntos de entrada de rendimiento de Registry para 10k, 50k y 100k requieren
que el proyecto proporcione los Gameplay Tags correspondientes. La creación de
tags durante la ejecución se rechaza de forma intencionada.

Estos resultados no demuestran objetivos empaquetados o Shipping, otras
plataformas, otras versiones de Unreal Engine, comportamiento completo en
ejecución ni subconjuntos arbitrarios.

`Samples/PGXDemo` demuestra Message, GameFlow, Save e InputBuffer. Los otros 22
plugins se cargan y enlazan, pero el ejemplo no demuestra su comportamiento
durante la ejecución.
