# Simulation Harness

`PGXSimHarness` is an editor-only verification and demonstration plugin. It
composes selected PGX systems, creates controlled demo state and reports each
surface as implemented, partial or missing.

<!-- pgx-docs:guide-pgxsimharness -->
## Plugin architecture

[Español](ES-Simulation-Harness) · [All plugins](Public-Plugin-Matrix).

Editor verification, demo population and partial/missing coverage reporting.

PGXSimHarness: 1 declared module and 21 enabled plugin dependencies in its descriptor. This is not an execution order.

```mermaid
flowchart LR
  accTitle: Architecture of PGXSimHarness
  accDescr: PGXSimHarness: 1 declared module and 21 enabled plugin dependencies in its descriptor. This is not an execution order.
  P["PGXSimHarness"]
  M0["PGXSimHarnessEditor"]
  P -->|Editor| M0
  D0["PGXCore"]
  P -. requires .-> D0
  D1["PGXGameFlow"]
  P -. requires .-> D1
  D2["PGXSave"]
  P -. requires .-> D2
  D3["PGXPSO"]
  P -. requires .-> D3
  D4["PGXLoading"]
  P -. requires .-> D4
  D5["PGXMGOS"]
  P -. requires .-> D5
  D6["PGXAudio"]
  P -. requires .-> D6
  D7["PGXSpawn"]
  P -. requires .-> D7
  D8["PGXAI"]
  P -. requires .-> D8
  D9["PGXAbility"]
  P -. requires .-> D9
  D10["PGXDocs"]
  P -. requires .-> D10
  D11["PGXInput"]
  P -. requires .-> D11
  D12["PGXUI"]
  P -. requires .-> D12
  D13["PGXCamera"]
  P -. requires .-> D13
  D14["PGXInteraction"]
  P -. requires .-> D14
  D15["PGXInventory"]
  P -. requires .-> D15
  D16["PGXColony"]
  P -. requires .-> D16
  D17["PGXCrafting"]
  P -. requires .-> D17
  D18["PGXEnvironment"]
  P -. requires .-> D18
  D19["PGXTrade"]
  P -. requires .-> D19
  D20["PGXVehicles"]
  P -. requires .-> D20
```

[Open full SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxsimharness.svg) · [Mermaid source](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxsimharness.mmd).

Solid lines: declared modules and their Unreal types. Dotted lines: plugin dependencies. Not an execution order.

| Module | Type | Descriptor phase |
|---|---|---|
| `PGXSimHarnessEditor` | Editor | Default |

Plugin dependencies: `PGXCore`, `PGXGameFlow`, `PGXSave`, `PGXPSO`, `PGXLoading`, `PGXMGOS`, `PGXAudio`, `PGXSpawn`, `PGXAI`, `PGXAbility`, `PGXDocs`, `PGXInput`, `PGXUI`, `PGXCamera`, `PGXInteraction`, `PGXInventory`, `PGXColony`, `PGXCrafting`, `PGXEnvironment`, `PGXTrade`, `PGXVehicles`.

**Candidate scope.** A diagnostic tool, not proof that every system is complete.

Source guide for **PGX v0.2.0 Development Preview**. Check the release files and validation boundary for your engine patch.
<!-- /pgx-docs:guide-pgxsimharness -->

## What it can show

- whether a registered harness case can create its expected editor/runtime state;
- whether selected Blueprint/native seams return observable results;
- which plugins have no harness case or only partial coverage;
- reproducible diagnostics for a specific release revision.

## What it cannot prove

- completeness of a plugin;
- a clean build of the exported release;
- packaged-game behavior;
- network, platform or performance compatibility;
- correctness of systems that have no registered harness case.

A green harness case is evidence for that case only. Missing and partial entries
must remain visible in reports.

`LogRoundtrip` and `EnvironmentSmoke` report environmental N/A when a commandlet
or headless context has no live game world. Successful compilation, linking and
the broader Automation suite do not provide runtime coverage for those paths.

See [Build and Validation](Build-and-Validation), [Quality Assurance](Quality-Assurance)
and [Known Issues](Known-Issues).
