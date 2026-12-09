<!-- PGX-WIKI-ES/1 source=es/Project-Scaffold.md source-sha256=85aa9d11906bf6c7c210c44b754ff810b884d9cdf727a4d78cb6363f5daf0e00 body-sha256=3ad6c5a6b481199e45a87da1958f9ac40dd1ab0cfcaa72ee46bb19d133c964bb -->
# PGXScaffold

Plantillas y planes de creación con validación, ejecución y reversión.

<!-- pgx-docs:guide-pgxscaffold -->
## Arquitectura del plugin

[English](Project-Scaffold) · [Todos los plugins](ES-Public-Plugin-Matrix).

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

[Abrir SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxscaffold.svg) · [Fuente Mermaid](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxscaffold.mmd).

Línea continua: módulo declarado y tipo Unreal. Línea discontinua: dependencia de otro plugin. No es un orden de ejecución.

| Módulo | Tipo | Fase del descriptor |
|---|---|---|
| `PGXScaffoldEditor` | Editor | Default |

Dependencias de plugin: `PGXCore`.

**Alcance de la candidata.** El proyecto debe revisar los resultados generados.

La documentación de la candidata no cambia la descarga publicada de v0.1.1.
<!-- /pgx-docs:guide-pgxscaffold -->
