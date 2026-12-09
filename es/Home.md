# Wiki de PGX Framework

> **Vista previa de desarrollo (`0.x`):** PGX se publica para evaluar su
> arquitectura y sus API mientras continúa el desarrollo. Puede haber cambios
> incompatibles y no se recomienda todavía para producción.

[English](../Home) · [Primeros pasos](Getting-Started) ·
[Matriz pública](Public-Plugin-Matrix)

<!-- pgx-docs:find-guides -->
**Documentación por plugin:** [guías y diagramas de los 26 plugins](Public-Plugin-Matrix). Para distinguir memoria y persistencia, abre [PGXSave](Save-System).
<!-- /pgx-docs:find-guides -->

## PGX v0.2.0 Development Preview: qué se ha comprobado

PGX pone la infraestructura dentro de Unreal; tú haces el gameplay. PGX v0.2.0 integra 26 plugins y 48 módulos: guardado, configuración, audio y flujo de estados, entre otros. En Windows, Editor y Shipping compilaron con UE **5.6.1, 5.7.4 y 5.8.4**, y pasaron **421/421 pruebas públicas por motor**. Las 95 pruebas de las herramientas de distribución también pasaron. Arrancar la demo sin ventana no certifica el renderizado ni el control de un jugador.

Descarga el ZIP de fuentes para desarrollar. [ZIP de fuentes](https://github.com/platanogames/PGX-Framework/releases/download/v0.2.0/PGX-Framework-v0.2.0-Sources.zip) · Estamos preparando una demo usable con todo lo nuevo de v0.2.0, que publicaremos junto con el harness para que puedas probarlo. El [changelog completo](https://github.com/platanogames/PGX-Framework/blob/release/CHANGELOG.md), con todas las mejoras y los arreglos, ya está publicado.

## Rutas de versión y motor

- [`PGX v0.1.1 · Unreal Engine 5.7.4`](https://github.com/platanogames/PGX-Framework/tree/release) — `versions/pgx-v0.1.1/ue-5.7.4/`, precisión de parche y validación completa.
- [`PGX v0.1.0 · Unreal Engine 5.6`](https://github.com/platanogames/PGX-Framework/tree/release) — `versions/pgx-v0.1.0/ue-5.6/`, precisión de versión menor; no se registró un parche 5.6 exacto.

## Alcance de v0.1.1

La Development Preview `v0.1.1` contiene **26 plugins y 48 módulos** en una
constelación compatible. Se conserva bajo `versions/pgx-v0.1.1/ue-5.7.4/` en la única rama
`release`.

- Fundación: PGXCore.
- Sistemas preliminares consolidados: Audio, Game Flow, Loading, MGOS, PSO y Save.
- Versiones funcionales: Ability, Crafting, Input, Interaction, Inventory,
  Spawn y Trade.
- Versiones estructuradas: AI, Camera, Colony, Environment, UI y Vehicles.
- Herramientas: Docs, Editor Tools, Scaffold, Simulation Harness, Tutorials y
  Version Control.

Online, Multiplayer, Materials, VFX, Animation y Cinematic quedan fuera.

El candidato exportado superó 792/792 acciones de Editor, 414/414 acciones de
Game, 242/242 pruebas de Automation de Editor, 115/115 pruebas de Automation de
Game y 3/3 pruebas `PGX.Demo` en Unreal Engine 5.7.4, con objetivos Windows
Development. Consulta [Compilación y validación](Build-and-Validation) para ver
los límites de estos resultados.

El proyecto `Samples/PGXDemo` demuestra Message, GameFlow, Save e InputBuffer.
Los otros 22 plugins están presentes para validar dependencias, carga y
enlazado, no como demostración completa de su comportamiento durante la ejecución.

Consulta [Plugins preliminares](Early-Preview-Plugins),
[Simulation Harness](Simulation-Harness) y [Problemas conocidos](Known-Issues).
