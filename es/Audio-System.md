# PGXAudio

Reproducción, canales, música, diálogo, mezcla y reutilización de reproductores.

<!-- pgx-docs:guide-pgxaudio -->
## Arquitectura del plugin

[English](../Audio-System) · [Todos los plugins](Public-Plugin-Matrix).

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

[Abrir SVG](../diagrams/es/pgxaudio.svg) · [Fuente Mermaid](../diagrams/es/pgxaudio.mmd).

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
