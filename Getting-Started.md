# Getting Started

[Español](ES-Getting-Started)

<!-- pgx-docs:demo-counter -->
## Demo: when does an interaction count?

The demo chooses the next number, GameFlow validates the state and Save persists the data. The counter is confirmed only when saving succeeds. On failure it restores the prior value and requests the previous state when applicable.

```mermaid
flowchart TD
  accTitle: Demo: when does an interaction count?
  accDescr: The demo chooses the next number, GameFlow validates the state and Save persists the data. The counter is confirmed only when saving succeeds. On failure it restores the prior value and requests the previous state when applicable.
  A["The demo receives an interaction"] --> B["Calculate the next counter value"]
  B --> C{"Does GameFlow accept the state change?"}
  C -->|No| F["Stop without writing the new value"]
  C -->|Yes| D["Write the provisional value to the domain"]
  D --> E{"Does SaveContext succeed?"}
  E -->|Yes| G["Confirm the new counter"]
  E -->|No| H["Restore the previous in-memory value"]
  H --> I["Request the previous state if applicable"]
```

[Open full SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/demo-contador.svg) · [Mermaid source](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/en/demo-contador.mmd).
<!-- /pgx-docs:demo-counter -->

## Start with v0.2.0

For development, use the source ZIP and review its dependencies. The Win64 demos for trying the sample without Unreal Editor will be published separately. [Source ZIP](https://github.com/platanogames/PGX-Framework/releases/download/v0.2.0/PGX-Framework-v0.2.0-Sources.zip) · We are preparing a usable demo with everything new in v0.2.0, which we will publish together with the harness so you can try it out. The full [changelog](https://github.com/platanogames/PGX-Framework/blob/release/CHANGELOG.md), with all improvements and fixes, is already published.

## Historical v0.1.1 boundary

The `v0.1.1` snapshot contains 26 plugins and 48 modules. On Unreal Engine 5.7.4
with Windows Development targets, it passed 792/792 Editor build actions,
414/414 Game build actions, 242/242 Editor Automation tests, 115/115 Game
Automation tests and 3/3 `PGX.Demo` tests. See
[Build and Validation](Build-and-Validation) for the limits of those results.

## Install the historical v0.1.1 preview

1. Prefer the version-specific artifact attached to the `v0.1.1` GitHub Release.
   GitHub automatic source archives contain the cumulative catalog.
2. Close the Unreal Editor.
3. From `versions/pgx-v0.1.1/ue-5.7.4/Plugins/`, copy the required plugin folders without
   renaming them.
4. Include PGXCore and every plugin/engine dependency declared by the selected
   descriptors.
5. Regenerate project files and compile the intended target.
6. Run the tests and editor checks relevant to the selected plugins.
7. Enable and configure one system at a time.

Do not bypass missing dependency warnings. No arbitrary subset is currently
claimed as validated.

To inspect a configured integration, open
`versions/pgx-v0.1.1/ue-5.7.4/Samples/PGXDemo/PGXDemo.uproject`. It demonstrates Message,
GameFlow, Save and InputBuffer. The other 22 plugins are present for dependency,
loading and linking checks, not as runtime demonstrations.

## Suggested evaluation path

1. [PGXCore](Core-Foundation)
2. One established system from the [Plugin Matrix](Public-Plugin-Matrix)
3. One [Early Preview Plugin](Early-Preview-Plugins)
4. Its settings, Data Assets and public API
5. Its logs, observables and inspector
6. [Simulation Harness](Simulation-Harness), interpreted as partial evidence

Issue reports should record the PGX revision, Unreal version, platform, target,
enabled plugins, reproduction steps and a focused sanitized log.
