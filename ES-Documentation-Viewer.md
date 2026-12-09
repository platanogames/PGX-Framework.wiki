<!-- PGX-WIKI-ES/1 source=es/Documentation-Viewer.md source-sha256=e809c2cfc8e195241506d8c5111ff87a12af52201158973db5b4f04d283f7a97 body-sha256=c361782dd1b7183cb722586c2462c52fea57fd0b89893b2d3bcb239eb26f486a -->
# PGXDocs

Registro de documentación, Markdown, búsqueda, enlaces y visor del editor.

<!-- pgx-docs:guide-pgxdocs -->
## Arquitectura del plugin

[English](Documentation-Viewer) · [Todos los plugins](ES-Public-Plugin-Matrix).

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

[Abrir SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxdocs.svg) · [Fuente Mermaid](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxdocs.mmd).

Línea continua: módulo declarado y tipo Unreal. Línea discontinua: dependencia de otro plugin. No es un orden de ejecución.

| Módulo | Tipo | Fase del descriptor |
|---|---|---|
| `PGXDocs` | Editor | Default |
| `PGXDocsEditor` | Editor | Default |

Dependencias de plugin: `PGXCore`.

**Alcance de la candidata.** No se garantiza el descubrimiento automático de proveedores.

### Puntos de entrada

- `UPGXDocsSettings` — `Plugins/PGXDocs/Source/PGXDocs/Public/PGXDocsSettings.h`

La documentación de la candidata no cambia la descarga publicada de v0.1.1.
<!-- /pgx-docs:guide-pgxdocs -->
