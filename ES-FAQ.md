<!-- PGX-WIKI-ES/1 source=es/FAQ.md source-sha256=68346007d7bd4718780b4c75922a71376e80d80cb38528dc1f0e77073198629f body-sha256=6fb7399a04899664bdae3f412c1fd792cd7209c559468c66878b23dc85980ce6 -->
# Preguntas frecuentes

[English](FAQ)

## ¿Está PGX listo para producción?

No. Es una vista previa de desarrollo para evaluación y comentarios técnicos.

## ¿Qué se publica?

PGX v0.2.0 reúne 26 plugins y 48 módulos para evaluar en Windows con Unreal 5.6.1, 5.7.4 y 5.8.4. [ZIP de fuentes](https://github.com/platanogames/PGX-Framework/releases/download/v0.2.0/PGX-Framework-v0.2.0-Sources.zip) · Estamos preparando una demo usable con todo lo nuevo de v0.2.0, que publicaremos junto con el harness para que puedas probarlo. El [changelog completo](https://github.com/platanogames/PGX-Framework/blob/release/CHANGELOG.md), con todas las mejoras y los arreglos, ya está publicado.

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
