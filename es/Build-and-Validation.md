# Compilación y validación

## Evidencia verificada

- 26 plugins, 48 módulos y 1.305 archivos de plugin exportados.
- Unreal Engine 5.6, con objetivos Windows Development.
- Recompilación limpia de Editor: 778/778 acciones superadas.
- Recompilación limpia de Game: 417/417 acciones superadas.
- Automation de Editor: 232/232 superadas, sin fallos ni pruebas omitidas.
- Automation de Game: 112/112 superadas, sin fallos ni pruebas omitidas.
- Automation combinada: 344/344 superadas.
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
