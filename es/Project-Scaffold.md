# PGXScaffold

Plantillas y planes de creación con validación, ejecución y reversión.

<!-- pgx-docs:guide-pgxscaffold -->
## Arquitectura del plugin

[English](../Project-Scaffold) · [Todos los plugins](Public-Plugin-Matrix).

Plantillas y planes de creación con validación, ejecución y reversión.

PGXScaffold: 1 módulos declarados y 1 dependencias de plugin habilitadas en su descriptor. No es un orden de ejecución.

```mermaid
flowchart LR
  accTitle: Arquitectura de PGXScaffold
  accDescr: PGXScaffold: 1 módulos declarados y 1 dependencias de plugin habilitadas en su descriptor. No es un orden de ejecución.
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

La documentación de la candidata no cambia la descarga publicada de v0.1.1.
<!-- /pgx-docs:guide-pgxscaffold -->
