<!-- PGX-WIKI-ES/1 source=es/FAQ.md source-sha256=42be473f615bf53ddd0d734344c87a51ddf0db3fe8d55385eeac2ac3ffe62ddd body-sha256=50832b4ff9f231eeecfe6602bd6a0331da7ed1e74af5232efc9a0c102a07a2ed -->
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

En un Windows limpio, el lanzador de la candidata para UE 5.6.1 pidió el redistribuible Microsoft Visual C++ 2015–2022 (x64) antes de abrir el juego. Es un componente de Windows, no Unreal Editor. Aún no se ha verificado el arranque después de instalar ese requisito. El paquete de fuentes es una descarga distinta, destinada a desarrollo.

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
