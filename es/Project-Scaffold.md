# PGXScaffold

Plantillas y planes de creación con validación, ejecución y reversión.

<!-- pgx-docs:guide-pgxscaffold -->
## Arquitectura del plugin

[English](../Project-Scaffold) · [Todos los plugins](Public-Plugin-Matrix).

Plantillas y planes de creación con validación, ejecución y reversión.

PGXScaffold: 1 módulo declarado y 1 dependencia de plugin habilitada en su descriptor. No es un orden de ejecución.

```mermaid
flowchart LR
  accTitle: Arquitectura de PGXScaffold
  accDescr: PGXScaffold: 1 módulo declarado y 1 dependencia de plugin habilitada en su descriptor. No es un orden de ejecución.
  P["PGXScaffold"]
  M0["PGXScaffoldEditor"]
  P -->|Editor| M0
  D0["PGXCore"]
  P -. depende de .-> D0
```

[Abrir SVG](../diagrams/es/pgxscaffold.svg) · [Fuente Mermaid](../diagrams/es/pgxscaffold.mmd).

Línea continua: módulo declarado y tipo Unreal. Línea discontinua: dependencia de otro plugin. No es un orden de ejecución.

| Módulo | Tipo | Fase del descriptor |
|---|---|---|
| `PGXScaffoldEditor` | Editor | Default |

Dependencias de plugin: `PGXCore`.

**Alcance de la candidata.** El proyecto debe revisar los resultados generados.

Guía de las fuentes de **PGX v0.2.0 Development Preview**. Consulta los archivos de la versión y los límites de validación de tu parche.
<!-- /pgx-docs:guide-pgxscaffold -->
