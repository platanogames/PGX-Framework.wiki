<!-- PGX-WIKI-ES/1 source=es/Audio-System.md source-sha256=336c32acc4e82dcad816bf5599ed51503d42503f990fca7ead48843def90ec7b body-sha256=9408fefb4b5fe6f6c9d3c398fc2afde4d74082eb4a992ae4316d206c7a4b14c1 -->
# PGXAudio

Reproducción, canales, música, diálogo, mezcla y reutilización de reproductores.

<!-- pgx-docs:guide-pgxaudio -->
## Arquitectura del plugin

[English](Audio-System) · [Todos los plugins](ES-Public-Plugin-Matrix).

Reproducción, canales, música, diálogo, mezcla y reutilización de reproductores.

PGXAudio: 2 módulos declarados y 2 dependencias de plugin habilitadas en su descriptor. No es un orden de ejecución.

```mermaid
flowchart LR
  accTitle: Arquitectura de PGXAudio
  accDescr: PGXAudio: 2 módulos declarados y 2 dependencias de plugin habilitadas en su descriptor. No es un orden de ejecución.
  P["PGXAudio"]
  M0["PGXAudioRuntime"]
  P -->|Runtime| M0
  M1["PGXAudioEditor"]
  P -->|Editor| M1
  D0["PGXCore"]
  P -. depende de .-> D0
  D1["AudioModulation"]
  P -. depende de .-> D1
```

[Abrir SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxaudio.svg) · [Fuente Mermaid](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/pgxaudio.mmd).

Línea continua: módulo declarado y tipo Unreal. Línea discontinua: dependencia de otro plugin. No es un orden de ejecución.

| Módulo | Tipo | Fase del descriptor |
|---|---|---|
| `PGXAudioRuntime` | Runtime | Default |
| `PGXAudioEditor` | Editor | Default |

Dependencias de plugin: `PGXCore`, `AudioModulation`.

**Alcance de la candidata.** Coexisten el backend clásico y Audio Modulation; la cobertura entre plataformas es limitada.

### Puntos de entrada

- `UPGXAudioMixSubsystem` — `Plugins/PGXAudio/Source/PGXAudioRuntime/Public/Mix/PGXAudioMixSubsystem.h`
- `UPGXAudioSubsystem` — `Plugins/PGXAudio/Source/PGXAudioRuntime/Public/PGXAudioSubsystem.h`
- `UPGXAudioComponent` — `Plugins/PGXAudio/Source/PGXAudioRuntime/Public/Component/PGXAudioComponent.h`

Guía de las fuentes de **PGX v0.2.0 Development Preview**. Consulta los archivos de la versión y los límites de validación de tu parche.
<!-- /pgx-docs:guide-pgxaudio -->
