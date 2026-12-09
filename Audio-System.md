# PGXAudio

PGXAudio is a data-driven runtime/editor plugin for playback, channels, music,
dialogue, pooling and mixing.

<!-- pgx-docs:guide-pgxaudio -->
## Plugin architecture

[Español](ES-Audio-System) · [All plugins](Public-Plugin-Matrix).

Data-driven playback, channels, music/dialogue, pooling, mixing and legacy/Audio Modulation backends.

PGXAudio: 2 declared modules and 2 enabled plugin dependencies in its descriptor. This is not an execution order.

```mermaid
flowchart LR
  accTitle: Architecture of PGXAudio
  accDescr: PGXAudio: 2 declared modules and 2 enabled plugin dependencies in its descriptor. This is not an execution order.
  P["PGXAudio"]
  M0["PGXAudioRuntime"]
  P -->|Runtime| M0
  M1["PGXAudioEditor"]
  P -->|Editor| M1
  D0["PGXCore"]
  P -. requires .-> D0
  D1["AudioModulation"]
  P -. requires .-> D1
```

[Open full SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxaudio.svg) · [Mermaid source](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/pgxaudio.mmd).

Solid lines: declared modules and their Unreal types. Dotted lines: plugin dependencies. Not an execution order.

| Module | Type | Descriptor phase |
|---|---|---|
| `PGXAudioRuntime` | Runtime | Default |
| `PGXAudioEditor` | Editor | Default |

Plugin dependencies: `PGXCore`, `AudioModulation`.

**Candidate scope.** Cross-platform and packaged-runtime coverage remains limited.

### Entry points

- `UPGXAudioMixSubsystem` — `Plugins/PGXAudio/Source/PGXAudioRuntime/Public/Mix/PGXAudioMixSubsystem.h`
- `UPGXAudioSubsystem` — `Plugins/PGXAudio/Source/PGXAudioRuntime/Public/PGXAudioSubsystem.h`
- `UPGXAudioComponent` — `Plugins/PGXAudio/Source/PGXAudioRuntime/Public/Component/PGXAudioComponent.h`

Source guide for **PGX v0.2.0 Development Preview**. Check the release files and validation boundary for your engine patch.
<!-- /pgx-docs:guide-pgxaudio -->

## Modules

- `PGXAudioRuntime`
- `PGXAudioEditor`

The plugin depends on PGXCore and Unreal's AudioModulation plugin.

## Architecture

Configuration, profiles and channel assets describe authored policy. The audio
subsystem resolves that policy and delegates playback to an audio backend. The
current code supports legacy and Audio Modulation backend paths.

Projects can extend the abstract audio backend, use the audio component, or
author config, profile and channel assets. The plugin also exposes a Blueprint
library and delegates. Its editor module provides audio inspection and authoring
tools.

This preview does not claim a single mandatory backend or packaged-platform
matrix.
