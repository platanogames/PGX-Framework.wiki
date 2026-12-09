# PGXDocs

PGXDocs provides a documentation registry, Markdown rendering, navigation,
search, link validation, file watching and an editor viewer.

<!-- pgx-docs:guide-pgxdocs -->
## Plugin architecture

[Español](ES-Documentation-Viewer) · [All plugins](Public-Plugin-Matrix).

Documentation roots, registry, Markdown rendering, tree/search/link validation, watching and editor viewer.

PGXDocs: 2 declared modules and 1 enabled plugin dependency in its descriptor. This is not an execution order.

```mermaid
flowchart LR
  accTitle: Architecture of PGXDocs
  accDescr: PGXDocs: 2 declared modules and 1 enabled plugin dependency in its descriptor. This is not an execution order.
  P["PGXDocs"]
  M0["PGXDocs"]
  P -->|Editor| M0
  M1["PGXDocsEditor"]
  P -->|Editor| M1
  D0["PGXCore"]
  P -. requires .-> D0
```

[Open full SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxdocs.svg) · [Mermaid source](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxdocs.mmd).

Solid lines: declared modules and their Unreal types. Dotted lines: plugin dependencies. Not an execution order.

| Module | Type | Descriptor phase |
|---|---|---|
| `PGXDocs` | Editor | Default |
| `PGXDocsEditor` | Editor | Default |

Plugin dependencies: `PGXCore`.

**Candidate scope.** Automatic provider discovery is not yet a documented guarantee.

### Entry points

- `UPGXDocsSettings` — `Plugins/PGXDocs/Source/PGXDocs/Public/PGXDocsSettings.h`

Source guide for **PGX v0.2.0 Development Preview**. Check the release files and validation boundary for your engine patch.
<!-- /pgx-docs:guide-pgxdocs -->

## Modules

- `PGXDocs`
- `PGXDocsEditor`

Projects can index their own documentation, plugin documentation and additional
configured directories. Public documents should use repository-relative links
and remain inside distributable directories.

An `IPGXDocumentationProvider` interface is present, but automatic provider
discovery is not claimed as a verified extension path in this preview.

PGXDocs is not currently documented as packaged-runtime safe.
