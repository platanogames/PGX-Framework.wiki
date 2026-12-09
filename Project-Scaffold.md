# PGXScaffold

PGXScaffold is an editor-only project scaffolding workflow.

<!-- pgx-docs:guide-pgxscaffold -->
## Plugin architecture

[Español](ES-Project-Scaffold) · [All plugins](Public-Plugin-Matrix).

Project analysis, templates, build plans, validation, transactional execution and rollback.

PGXScaffold: 1 declared module and 1 enabled plugin dependency in its descriptor. This is not an execution order.

```mermaid
flowchart LR
  accTitle: Architecture of PGXScaffold
  accDescr: PGXScaffold: 1 declared module and 1 enabled plugin dependency in its descriptor. This is not an execution order.
  P["PGXScaffold"]
  M0["PGXScaffoldEditor"]
  P -->|Editor| M0
  D0["PGXCore"]
  P -. requires .-> D0
```

[Open full SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxscaffold.svg) · [Mermaid source](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxscaffold.mmd).

Solid lines: declared modules and their Unreal types. Dotted lines: plugin dependencies. Not an execution order.

| Module | Type | Descriptor phase |
|---|---|---|
| `PGXScaffoldEditor` | Editor | Default |

Plugin dependencies: `PGXCore`.

**Candidate scope.** Generated output still requires project review.

Source guide for **PGX v0.2.0 Development Preview**. Check the release files and validation boundary for your engine patch.
<!-- /pgx-docs:guide-pgxscaffold -->

## Module

- `PGXScaffoldEditor`

## Flow

1. analyze the project;
2. select and resolve registered templates;
3. generate a build plan;
4. validate the plan;
5. preview the planned changes;
6. execute transactionally;
7. record the result and keep a rollback path.

Extensions can register templates through the public scaffold template registry
and use the public template/plan types. Generated output should always be
reviewed before commit.
