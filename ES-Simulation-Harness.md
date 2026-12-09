<!-- PGX-WIKI-ES/1 source=es/Simulation-Harness.md source-sha256=e3a15c515f8b2a8406866fd1ffac6be9df6360640875e9937c4c579acd934812 body-sha256=3327417ab9cfdf4c3a0a78805de4753b2e80fa4d0f7329423d7484dfd3e2df71 -->
# Simulation Harness

`PGXSimHarness` es un plugin exclusivo del editor para verificación y
demostración. Crea estado controlado y reporta cobertura implementada, parcial o
ausente.

Puede aportar evidencia para un caso concreto, pero no demuestra que un plugin
esté completo, que el árbol exportado compile desde limpio ni que funcione un
juego empaquetado.

Las entradas parciales y ausentes deben permanecer visibles.

Consulta [Compilación y validación](ES-Build-and-Validation) y
[Problemas conocidos](ES-Known-Issues).

<!-- pgx-docs:guide-pgxsimharness -->
## Arquitectura del plugin

[English](Simulation-Harness) · [Todos los plugins](ES-Public-Plugin-Matrix).

Población de demos y verificación desde el editor, incluida la cobertura parcial o ausente.

PGXSimHarness: 1 módulo declarado y 21 dependencias de plugin habilitadas en su descriptor. No es un orden de ejecución.

```mermaid
flowchart LR
  accTitle: Arquitectura de PGXSimHarness
  accDescr: PGXSimHarness: 1 módulo declarado y 21 dependencias de plugin habilitadas en su descriptor. No es un orden de ejecución.
  P["PGXSimHarness"]
  M0["PGXSimHarnessEditor"]
  P -->|Editor| M0
  D0["PGXCore"]
  P -. depende de .-> D0
  D1["PGXGameFlow"]
  P -. depende de .-> D1
  D2["PGXSave"]
  P -. depende de .-> D2
  D3["PGXPSO"]
  P -. depende de .-> D3
  D4["PGXLoading"]
  P -. depende de .-> D4
  D5["PGXMGOS"]
  P -. depende de .-> D5
  D6["PGXAudio"]
  P -. depende de .-> D6
  D7["PGXSpawn"]
  P -. depende de .-> D7
  D8["PGXAI"]
  P -. depende de .-> D8
  D9["PGXAbility"]
  P -. depende de .-> D9
  D10["PGXDocs"]
  P -. depende de .-> D10
  D11["PGXInput"]
  P -. depende de .-> D11
  D12["PGXUI"]
  P -. depende de .-> D12
  D13["PGXCamera"]
  P -. depende de .-> D13
  D14["PGXInteraction"]
  P -. depende de .-> D14
  D15["PGXInventory"]
  P -. depende de .-> D15
  D16["PGXColony"]
  P -. depende de .-> D16
  D17["PGXCrafting"]
  P -. depende de .-> D17
  D18["PGXEnvironment"]
  P -. depende de .-> D18
  D19["PGXTrade"]
  P -. depende de .-> D19
  D20["PGXVehicles"]
  P -. depende de .-> D20
```

[Abrir SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxsimharness.svg) · [Fuente Mermaid](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxsimharness.mmd).

Línea continua: módulo declarado y tipo Unreal. Línea discontinua: dependencia de otro plugin. No es un orden de ejecución.

| Módulo | Tipo | Fase del descriptor |
|---|---|---|
| `PGXSimHarnessEditor` | Editor | Default |

Dependencias de plugin: `PGXCore`, `PGXGameFlow`, `PGXSave`, `PGXPSO`, `PGXLoading`, `PGXMGOS`, `PGXAudio`, `PGXSpawn`, `PGXAI`, `PGXAbility`, `PGXDocs`, `PGXInput`, `PGXUI`, `PGXCamera`, `PGXInteraction`, `PGXInventory`, `PGXColony`, `PGXCrafting`, `PGXEnvironment`, `PGXTrade`, `PGXVehicles`.

**Alcance de la candidata.** Es diagnóstico; no certifica que todos los sistemas estén completos.

Guía de las fuentes de **PGX v0.2.0 Development Preview**. Consulta los archivos de la versión y los límites de validación de tu parche.
<!-- /pgx-docs:guide-pgxsimharness -->
