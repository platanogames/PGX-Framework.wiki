# Preguntas frecuentes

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

## ¿Qué demuestra el proyecto de ejemplo?

`Samples/PGXDemo` demuestra Message, GameFlow, Save e InputBuffer. Los otros 22
plugins se cargan y enlazan, pero el ejemplo no demuestra su comportamiento
durante la ejecución.

## ¿Están completos todos los plugins?

No. La matriz separa sistemas consolidados, versiones funcionales y versiones
estructuradas. Consulta [Plugins preliminares](Early-Preview-Plugins).

## ¿Qué demuestra Simulation Harness?

Solo los casos que ejecuta y reporta. La cobertura parcial o ausente permanece
visible; no certifica que un sistema esté completo.

## ¿Qué queda excluido?

Online, Multiplayer, Materials, VFX, Animation y Cinematic no forman parte de
esta instantánea.
