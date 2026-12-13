# DeadSpace‑Cheats

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-b45309?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-9333ea?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-0284c7?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-7c3aed?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-0369a1?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a>
</div>

*Unlock the full potential of your Dead Space experience with a curated collection of in‑game enhancements, quality‑of‑life tweaks, and optional cheat‑style utilities. This repository offers a clean, well‑documented, and extensible framework for players who want to tailor the classic survival‑horror title to their personal play style, while preserving the core atmosphere of the game.*

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Key Features & Capabilities](#key-features--capabilities)
3. [Getting Started Quickly](#getting-started-quickly)
4. [Configuration & Customisation](#configuration--customisation)
5. [Supported Platforms & Compatibility Matrix](#supported-platforms--compatibility-matrix)
6. [Frequently Asked Questions](#frequently-asked-questions)
7. [How to Contribute](#how-to-contribute)
8. [License & Legal Information](#license--legal-information)

---

## Project Overview

DeadSpace‑Cheats is an open‑source, community‑driven repository that supplies a set of scripted modifications for the 2008 survival‑horror title **Dead Space** (and its sequel **Dead Space 2** where applicable). The goal is to give players **transparent, reversible, and well‑documented** options that can be toggled on‑the‑fly, without altering the original executable or requiring any form of reverse engineering that would breach the End‑User License Agreement (EULA).

The repository is built around a **modular architecture**: each feature lives in its own script file, is loaded via a lightweight loader, and can be enabled or disabled through a simple JSON configuration. This design makes it easy for newcomers to understand exactly what each tweak does, and for power users to compose their own custom setups.

All contributions are welcomed, provided they follow the coding conventions described in the *Contributing* section and respect the intellectual property rights of the original developers.

---

## Key Features & Capabilities

| Category | Description | Typical Use‑Case |
|----------|-------------|------------------|
| **Gameplay Tweaks** | Adjust health regeneration rates, stamina consumption, and enemy aggression levels. | Players who prefer a more relaxed pacing or want a heightened challenge. |
| **UI Enhancements** | Add a persistent HUD element showing ammo count, health bar, and objective tracker; enable custom cross‑hair styles. | Improves situational awareness without breaking immersion. |
| **Audio Controls** | Fine‑tune ambient volume, enable/disable specific sound cues, or replace certain tracks with user‑provided files. | Allows players to tailor the soundscape to personal preferences or accessibility needs. |
| **Camera Utilities** | Optional free‑camera mode, adjustable field‑of‑view, and smooth‑follow options for cut‑scenes. | Helpful for content creators, speed‑runners, or anyone who wants a more cinematic view. |
| **Save‑Game Helpers** | Automatic backup of save slots, quick‑load hotkeys, and optional “checkpoint skip” for testing purposes. | Reduces the risk of lost progress and speeds up iterative playtesting. |
| **Debug & Diagnostic Tools** | Real‑time FPS counter, memory usage display, and entity‑spawning console. | Useful for developers, modders, and advanced players who wish to explore the engine. |
| **Accessibility Options** | Colour‑blind friendly UI palettes, subtitle timing adjustments, and optional vibration feedback toggles. | Broadens the audience and ensures a comfortable experience for diverse players. |

Each feature is **opt‑in**: nothing is applied unless explicitly enabled in the `config.json` file. The repository also ships with a **sample configuration** that demonstrates the most common combinations, serving as a starting point for new users.

---

## Getting Started Quickly

Below is a step‑by‑step guide to get the core utilities up and running on a Windows PC. The same principles apply to macOS and Linux with minor path adjustments.

1. **Clone the Repository**
   ```bash
 git clone https://github.com/your‑username/DeadSpace-Cheats.git
 cd DeadSpace-Cheats
   ```

2. **Verify Prerequisites**
 - **Python 3.9+** (used for the loader script).
 - **Dead Space** installed via a legitimate platform (e.g., Steam, Origin).
 - Optional: **Visual C++ Redistributable** for the runtime libraries.

3. **Install Python Dependencies** (a one‑time operation)
   ```bash
 python -m pip install -r requirements.txt
   ```

4. **Place the Loader**
 Copy `loader.py` into the game’s root directory (the folder that contains `DeadSpace.exe`).

5. **Create the Configuration File**
 - Duplicate `config.sample.json` and rename the copy to `config.json`.
 - Edit the file with any text editor (e.g., Notepad++, VS Code).
 - Toggle the desired features using `true`/`false` flags.

6. **Launch the Game Through the Loader**
   ```bash
 python loader.py
   ```
 The loader will read `config.json`, inject the selected scripts, and then start the original executable.

7. **Confirm Activation**
 Once inside the game, you should see a small overlay indicating which modules are active. You can also open the in‑game console (`~` key) and type `list_modules` to view the current status.

**Optional: Create a Desktop Shortcut**
- Right‑click the desktop → *New → Shortcut*.
- Target: `C:\Path\To\Python\python.exe "C:\Path\To\DeadSpace-Cheats\loader.py"`
- Name it “Dead Space with Cheats”.

That’s it! You now have a fully functional, configurable environment that respects the original game files while offering a richer, more personalised experience.

---

## Configuration & Customisation

The heart of the system is the `config.json` file. It follows a straightforward hierarchical layout, allowing you to enable, disable, or fine‑tune each module independently. Below is an excerpt illustrating the structure:

```json
{
 "general": {
    "enable_logging": true,
    "log_level": "info"
 },

 "gameplay": {
    "health_regen_multiplier": 1.5,
    "stamina_consumption_factor": 0.75,
    "enemy_aggression": "normal"   // values: low, normal, high
 },

 "ui": {
    "show_ammo_counter": true,
    "crosshair_style": "dot",
    "hud_opacity": 0.85
 },

 "audio": {
    "master_volume": 0.9,
    "ambient_volume": 0.6,
    "custom_music_folder": "Music/Custom"
 },

 "camera": {
    "enable_freecam": false,
    "fov": 90,
    "smooth_cutscene": true
 },

 "save_helper": {
    "auto_backup": true,
    "backup_interval_minutes": 10,
    "quick_load_hotkey": "F9"
 },

 "debug": {
    "show_fps": false,
    "entity_spawner_enabled": false
 },

 "accessibility": {
    "colour_blind_palette": "deuteranopia",
    "subtitles_delay_ms": 250,
    "vibration_enabled": true
 }
}
```

### Editing Tips

| Tip | Explanation |
|-----|-------------|
| **Use comments sparingly** | JSON does not officially support comments; the example above uses `//` for illustration only. In practice, keep the file comment‑free or use a pre‑processor. |
| **Validate JSON** | Before launching, run `python -m json.tool config.json` to ensure the syntax is correct. |
| **Granular Overrides** | Each module can also read a secondary file located in `overrides/`. For example, `overrides/ui.json` will merge with the `ui` block, allowing per‑profile tweaks without editing the main file. |
| **Hot‑Reload** | While the game is running, press `Ctrl+Shift+R` to reload the configuration. This feature is limited to UI and audio modules to avoid destabilising core gameplay. |
| **Backup** | The loader automatically creates a timestamped copy of the previous `config.json` whenever you start the game. You can revert by renaming the backup file. |

### Extending the System

If you wish to add a new module:

1. Create a Python script under `modules/` (e.g., `my_new_feature.py`).
2. Define a `register()` function that receives the global `engine` object.
3. Add a corresponding entry in `config.json` under a new top‑level key.
4. Update `loader.py` to import the script when the flag is `true`.

A detailed developer guide is provided in `docs/Extending.md`.

---
