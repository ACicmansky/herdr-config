# Progress

## What Works
- **GitHub MCP Server**: Configured and active via `agy mcp` (`@modelcontextprotocol/server-github` over stdio with authentication).
- **Private Repository Created**: `https://github.com/ACicmansky/herdr-config` (private).
- **Code Pushed**: All configurations, custom layouts (`herdr-agy.json`), user mods (`agy-status`), themes, keybindings, and `.gitignore` pushed to `main`.
- **Tailscale Mesh**: Verified active between host Windows laptop `nb-andrej` (`100.98.21.12`) and Android `pixel-10-pro` (`100.119.97.66`). Ping succeeds bi-directionally.
- **Herdr Remote Automation**: `setup-ssh.ps1` and `Install-OpenSSH.bat` created to enable Windows OpenSSH Server and wire `hc` into system path for incoming mobile sessions.
- **Clickable Terminal File Links**: Fixed and verified!
  - Installed `leaf` terminal markdown viewer in both Windows and WSL.
  - Built and committed [`tools/leaf-launcher`](file:///C:/Users/Andrej/.config/herdr-app/tools/leaf-launcher) (`LeafLauncher.cs` and automated installer `setup-leaf.ps1`).
  - Fixed WSL UNC path conversion (`\\wsl.localhost\Ubuntu\...` -> `/home/...`).
  - Clicking any `.md` link in Herdr now opens a new tab inside Herdr running `leaf` with the target file (named after the `.md` file).
  - Exiting `leaf` (<kbd>q</kbd> or <kbd>Esc</kbd>) automatically closes the tab.
  - Gracefully falls back to Windows Terminal if Herdr is not currently open.
  - Created directory symlinks `C:\home` -> `\\wsl.localhost\Ubuntu\home` and `C:\mnt\c` -> `C:\`.
  - Configured global Antigravity rules in `~/.gemini/GEMINI.md` across Windows and WSL for Windows-compatible URI output (`file://wsl.localhost/Ubuntu/...` or `file:///C:/home/...`).

- **Community Skins Installed (2026-11-24)**:
  - Installed `neon-borough`, `polyflow-city`, `synthwave-84`, `World-of-Codecraft`, `night-city`, and `violet-ember` (layouts, themes, and 41 mods) with zero naming collisions against existing `personal` / `herdr-agy` setups.
  - Verified all 41 mods pass `herdr-app check` and live layout switching produces 0 errors.

- **Sound Mod & Library Integration**:
  - Imported and activated `mods/sound-library` and `mods/personal-chrome` from `updates.bundle`.
  - Normalized all sound paths to relative paths (`sounds\library\...`), enabling seamless git sharing across home and work notebooks.
  - Upgraded `layouts/herdr-agy.json` to include `personal-chrome` (with sound settings launcher and mute toggle button) alongside `agy-status` (live Antigravity quota counters).
  - Added a volume slider to the left of the speaker mute/unmute button in `mods/personal-chrome/main.js`, backed by `mods/personal-chrome/volume.ps1` (Windows Core Audio `ISimpleAudioVolume` for `herdr-app.exe`) and `sounds/silence.mp3` for silent session initialization.
  - Verified <kbd>Ctrl</kbd>+<kbd>,</kbd> triggers the Sound Library overlay.
  - All unit checks (`node mods\sound-library\test.cjs`) and layout validation pass with 0 errors.

- **Firstmate Worker Pane Indicator & Agent Docs**:
  - Added `mods/agy-status/worker.js` and `mods/agy-status/test.cjs`, and updated `mods/agy-status/main.js` with a high-contrast `WORKER · reply in Firstmate` badge pill while preserving all quota/popup functionality.
  - Added concise `AGENTS.local.md` (keeping `AGENTS.md` ignored in `.gitignore`) and `.agents/skills/herdr-mod-dev/SKILL.md` documenting Herdr mod architecture, verified repo invariants, and validation steps.
  - Verified with `node --check`, `node mods/agy-status/test.cjs`, and `herdr-app.exe check` on `mods/agy-status`.

## What's Left to Build
- Run elevated SSH installation on Windows (`setup-ssh.ps1`).
- Connect Herdr Android app to `100.98.21.12:22` as `Andrej`.
- Verify mobile inbox shows all local Windows & WSL spaces and active agents.
