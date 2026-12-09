<!-- PGX-WIKI-ES/1 source=es/FAQ.md source-sha256=8d740b199cb84a5a74ca9178c879cca4f06fc030e03c8d9815f081bcd50f3b5b body-sha256=8eba75eabc16b27ac400e7b98d9c43223d03a659fb88a848d3da93c09707eed7 -->
# Preguntas frecuentes

[English](FAQ)

## ¿Está PGX listo para producción?

No. Es una vista previa de desarrollo para evaluación y comentarios técnicos.

## ¿Qué se publica?

La versión preliminar `v0.1.1` contiene **26 plugins y 48 módulos** bajo
`versions/pgx-v0.1.1/ue-5.7.4/`. Su etiqueta, artefacto y notas definen el límite exacto.

## ¿Ha superado ya la compilación limpia ampliada?

Sí, dentro del límite documentado de Unreal Engine 5.7.4 y Windows Development.
El candidato superó 792/792 acciones de Editor, 414/414 acciones de Game,
242/242 pruebas de Automation de Editor, 115/115 pruebas de Automation de Game
y 3/3 pruebas `PGX.Demo`. Esto no demuestra compilaciones empaquetadas, otras
plataformas ni subconjuntos arbitrarios.

## ¿Por qué la demo Win64 pide Visual C++?

No necesitas Unreal Editor para ejecutar la demo Win64. En Windows recién instalados y sin Unreal, los lanzadores de UE 5.6.1 y 5.7.4 pidieron el redistribuible Microsoft Visual C++ 2015–2022 (x64) antes de abrir el juego. Aún no se ha comprobado el arranque tras instalarlo. La demo de UE 5.8.4 arrancó sin ejecutar ningún instalador y abrió sus tres archivos de datos. Esa prueba se hizo sin gráficos ni controles de jugador. Para desarrollar tu propio juego, usa el paquete de fuentes.

## ¿Qué demuestra el proyecto de ejemplo?

`Samples/PGXDemo` demuestra Message, GameFlow, Save e InputBuffer. Los otros 22
plugins se cargan y enlazan, pero el ejemplo no demuestra su comportamiento
durante la ejecución.

## ¿Están completos todos los plugins?

No. La matriz separa sistemas consolidados, versiones funcionales y versiones
estructuradas. Consulta [Plugins preliminares](ES-Early-Preview-Plugins).

## ¿Qué demuestra Simulation Harness?

Solo los casos que ejecuta y reporta. La cobertura parcial o ausente permanece
visible; no certifica que un sistema esté completo.

## ¿Qué queda excluido?

Online, Multiplayer, Materials, VFX, Animation y Cinematic no forman parte de
esta instantánea.
