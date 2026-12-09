# PGXDocs

Registro de documentación, Markdown, búsqueda, enlaces y visor del editor.

<!-- pgx-docs:guide-pgxdocs -->
## Arquitectura del plugin

[English](../Documentation-Viewer) · [Todos los plugins](Public-Plugin-Matrix).

Registro de documentación, Markdown, búsqueda, enlaces y visor del editor.

PGXDocs: 2 módulos declarados y 1 dependencia de plugin habilitada en su descriptor. No es un orden de ejecución.

```mermaid
flowchart LR
  accTitle: Arquitectura de PGXDocs
  accDescr: PGXDocs: 2 módulos declarados y 1 dependencia de plugin habilitada en su descriptor. No es un orden de ejecución.
  P["PGXDocs"]
  M0["PGXDocs"]
  P -->|Editor| M0
  M1["PGXDocsEditor"]
  P -->|Editor| M1
  D0["PGXCore"]
  P -. depende de .-> D0
```

[Abrir SVG](../diagrams/es/pgxdocs.svg) · [Fuente Mermaid](../diagrams/es/pgxdocs.mmd).

Línea continua: módulo declarado y tipo Unreal. Línea discontinua: dependencia de otro plugin. No es un orden de ejecución.

| Módulo | Tipo | Fase del descriptor |
|---|---|---|
| `PGXDocs` | Editor | Default |
| `PGXDocsEditor` | Editor | Default |

Dependencias de plugin: `PGXCore`.

**Alcance de la candidata.** No se garantiza el descubrimiento automático de proveedores.

### Puntos de entrada

- `UPGXDocsSettings` — `Plugins/PGXDocs/Source/PGXDocs/Public/PGXDocsSettings.h`

Guía de las fuentes de **PGX v0.2.0 Development Preview**. Consulta los archivos de la versión y los límites de validación de tu parche.
<!-- /pgx-docs:guide-pgxdocs -->
