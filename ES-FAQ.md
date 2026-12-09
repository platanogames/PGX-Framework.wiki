<!-- PGX-WIKI-ES/1 source=es/FAQ.md source-sha256=97ac74e3f7f08cae5512665ca601653df8a643f6acfc6fb69056aec7a76bb72f body-sha256=7ae48ead6d1efcbe1b5b5f1e46d36ed8b2cc4408e4b14c35c751a750bb99a167 -->
# Preguntas frecuentes

[English](FAQ)

## ¿Está PGX listo para producción?

No. Es una vista previa de desarrollo para evaluación y comentarios técnicos.

## ¿Qué se publica?

PGX v0.2.0 reúne 26 plugins y 48 módulos para evaluar en Windows con Unreal 5.6.1, 5.7.4 y 5.8.4. [ZIP de fuentes](https://github.com/platanogames/PGX-Framework/releases/download/v0.2.0/PGX-Framework-v0.2.0-Sources.zip) · Las demos Win64 se publicarán aparte cuando terminen sus comprobaciones.

## Referencia histórica: compilación limpia de v0.1.1

Sí, dentro del límite documentado de Unreal Engine 5.7.4 y Windows Development.
El candidato superó 792/792 acciones de Editor, 414/414 acciones de Game,
242/242 pruebas de Automation de Editor, 115/115 pruebas de Automation de Game
y 3/3 pruebas `PGX.Demo`. Esto no demuestra compilaciones empaquetadas, otras
plataformas ni subconjuntos arbitrarios.

## ¿Por qué la demo Win64 pide Visual C++?

No es Unreal Editor. Algunos sistemas Windows necesitan el redistribuible de Microsoft Visual C++ x64 para ejecutar la demo. Consulta el README del paquete correspondiente a tu parche; extraer el ZIP no instala el requisito.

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
