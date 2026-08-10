# Wiki de PGX Framework

> **Vista previa de desarrollo (`0.x`):** PGX se publica para evaluar su
> arquitectura y sus API mientras continúa el desarrollo. Puede haber cambios
> incompatibles y no se recomienda todavía para producción.

[English](../Home) · [Primeros pasos](Getting-Started) ·
[Matriz pública](Public-Plugin-Matrix)

## Alcance de v0.1.1

La Development Preview `v0.1.1` contiene **26 plugins y 48 módulos** en una
constelación compatible. Se conserva bajo `versions/v0.1.1/` en la única rama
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
