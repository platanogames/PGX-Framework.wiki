# PGXTutorials

Centro de tutoriales, indicaciones y acciones guiadas dentro del editor.

<!-- pgx-docs:guide-pgxtutorials -->
## Arquitectura del plugin

[English](../Plugin-PGXTutorials) · [Todos los plugins](Public-Plugin-Matrix).

Centro de tutoriales, indicaciones y acciones guiadas dentro del editor.

PGXTutorials: 1 módulo declarado y 2 dependencias de plugin habilitadas en su descriptor. No es un orden de ejecución.

```mermaid
flowchart LR
  accTitle: Arquitectura de PGXTutorials
  accDescr: PGXTutorials: 1 módulo declarado y 2 dependencias de plugin habilitadas en su descriptor. No es un orden de ejecución.
  P["PGXTutorials"]
  M0["PGXTutorialsEditor"]
  P -->|Editor| M0
  D0["PGXCore"]
  P -. depende de .-> D0
  D1["EditorScriptingUtilities"]
  P -. depende de .-> D1
```

[Abrir SVG](../diagrams/es/pgxtutorials.svg) · [Fuente Mermaid](../diagrams/es/pgxtutorials.mmd).

Línea continua: módulo declarado y tipo Unreal. Línea discontinua: dependencia de otro plugin. No es un orden de ejecución.

| Módulo | Tipo | Fase del descriptor |
|---|---|---|
| `PGXTutorialsEditor` | Editor | Default |

Dependencias de plugin: `PGXCore`, `EditorScriptingUtilities`.

**Alcance de la candidata.** No se promete una API pública de extensión estable en esta versión.

Guía de las fuentes de **PGX v0.2.0 Development Preview**. Consulta los archivos de la versión y los límites de validación de tu parche.
<!-- /pgx-docs:guide-pgxtutorials -->
