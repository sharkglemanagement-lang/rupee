<p align="center">
  <img src="https://raw.githubusercontent.com/sharkglemanagement-lang/rupee/main/rupee-logo.bmp" alt="RUPEE logo" width="180">
</p>

# RUPEE — LARP Community Enhanced Fork

# RUPEE

RUPEE is a Windows x64 compatibility runtime and launcher for running supported Xbox builds through a desktop interface.

## RUPEE 1.0.2

This release includes:

- RUPEE portable launcher
- Bundled RUPEE runtime
- Compiled replacement shader assets
- Series-S and Series-X profiles
- Configurable stream budget
- Automatic runtime and shader detection
- Game executable selection through the launcher

## Installation

1. Download the latest RUPEE release ZIP.
2. Extract it to a permanent folder.
3. Run:

   `target\release\rupee-launcher-ui.exe`

4. Select the folder containing:

   `game_scarlett_master.exe`
5. Choose the console profile and stream budget.
6. Click **Play**.

The first launch may take time while pipelines and shaders compile. Later launches can reuse the generated cache.

## Requirements

- Windows 10 or Windows 11 64-bit
- DirectX 12-compatible graphics hardware
- Current graphics drivers
- A legally installed game copy containing `game_scarlett_master.exe`

The game files are not included with RUPEE.

## LARP Foundation

RUPEE is based on the LARP Community Enhanced Fork and continues its work under the RUPEE project identity.

RUPEE retains the original LARP runtime concepts, compatibility environment variables, shader pipeline, graphics translation work, and Xbox compatibility architecture where applicable.

## Credits

Special thanks to the LARP developers and contributors for the original runtime, research, graphics work, compatibility layers, tooling, documentation, testing, and community improvements that made RUPEE possible.

Please review the original LARP repository and documentation for complete upstream attribution:

- Original project: https://github.com/gamingwithhomie/larp

RUPEE does not claim ownership of the original LARP work.

## License

RUPEE remains subject to the applicable licenses and notices inherited from its upstream components.

The LARP Community Enhanced Fork is licensed under GPL-3.0-or-later. See the included license files and upstream repository for the complete license text and attribution requirements.

## Compatibility Notice

RUPEE is provided for compatibility research and legitimate software use. Do not use it to bypass licensing, authentication, DRM, anti-cheat, or platform security.

Do not modify original game files.
