<!-- PGX-WIKI-ES/1 source=es/Audio-System.md source-sha256=fc6e642f6dfe090d201d6cd6c7e811d8af7f0e16d11ad52a564592460476de45 body-sha256=2ae928498122d07e495aa2af841df16ef73617532dae8ff4311e594bfdb08b4c -->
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

La documentación de la candidata no cambia la descarga publicada de v0.1.1.
<!-- /pgx-docs:guide-pgxaudio -->
