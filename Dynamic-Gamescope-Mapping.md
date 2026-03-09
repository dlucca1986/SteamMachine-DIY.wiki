[![Version](https://img.shields.io/badge/Version-1.0.0-blue.svg)](https://github.com/dlucca1986/SteamMachine-DIY)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Configuration](https://img.shields.io/badge/Logic-Dynamic%20YAML-blue.svg)](#)
[![Engine](https://img.shields.io/badge/Engine-DGM%20Injection-orange.svg)](#)


This page provides a practical guide to the **SteamMachine-DIY** configuration system. Under the new Python-based engine, the system uses **YAML** files to manage global behavior and per-game overrides, ensuring a clean, readable, and error-resilient setup.

---

## 🌎 Global System Config
**Path:** `~/.config/steamos_diy/config.yaml`

This file defines the system-wide environment and the default behavior of the **Gamescope** compositor. It consists of two main sections: `env_vars` and `flags`.

### 1. Environment Variables (`env_vars`)
These variables are injected into the system session and inherited by all games.
* **`GAME_WRAPPER`**: Sets the default performance tool (e.g., `gamemoderun`).
* **Hardware Toggles**: Variables like `STEAM_GAMESCOPE_VRR_SUPPORTED` enable specific features within the Steam UI.

### 2. Gamescope Flags (`flags`)
This is a **YAML List** that defines how Gamescope should render the session.
* **Resolution**: `-W 1920` and `-H 1080` (Output resolution).
* **Upscaling**: `-F fsr` (AMD FidelityFX) and `--sharpness 5`.
* **Performance**: `--rt` (Realtime scheduling) and `--immediate-flips` (Low latency/Tearing).

#### ⚠️ Essential Syntax Rule
In YAML, parameters and values must be enclosed in the **same set of quotes** to be parsed correctly by the launcher.
* ✅ **Correct**: `- "-F fsr"`
* ❌ **Wrong**: `- "-F" "fsr"` or `- -F fsr`

---

## 🎮 Per-Game Overrides (`sdy`)
**Path:** `~/.config/steamos_diy/games.d/[AnyName].yaml`

While the Global Config handles the "window" (Gamescope), `sdy.py` handles the **individual game execution**. The system identifies the correct profile by scanning the **content** of the files for a matching ID, ensuring that logic remains consistent even if files are renamed.


### 🛠️ Key Features

* **Identification**: Profiles are linked to games via `SDY_ID:` or `STEAM_APPID:` inside the YAML. This means you can name the file whatever you like (e.g., `cyberpunk_modded.yaml`) and the engine will still find it.
* **Smart Fallback**: If no ID matches, `sdy` intelligently searches for a profile named after the game's executable, its parent directory, or the provided `eff_name`.
* **Environment Merging**: Any variable defined in the `env_vars` section here will overwrite the global settings from `config.yaml` for this specific game only.

---

## 📝 Configuration Templates

### Global Config Reference (`config.example.yaml`)
```yaml
# --- GLOBAL ENVIRONMENT VARIABLES ---
env_vars:
  STEAM_GAMESCOPE_VRR_SUPPORTED: "1"
  GAME_WRAPPER: "gamemoderun"
  GAME_EXTRA_ARGS: ""

# --- GLOBAL GAMESCOPE FLAGS ---
flags:
  - "-W 1280"
  - "-H 720"
  - "-F fsr"
  - "--sharpness 5"
  - "--rt"
  - "--immediate-flips"
```

### Game Profile Template (`game.example.yaml`)
```yaml
# Identification (Used by sdy.py to match the game automatically)
SDY_ID: 1091500

"GAME_WRAPPER": "mangohud gamemoderun"
"GAME_EXTRA_ARGS": "--skip-intro"

env_vars:
  "DXVK_HUD": ""
  "MANGOHUD_CONFIG": ""
```

## 🚀 Future-Proof Design: DGM Engine
The **Dynamic Gamescope Mapping (DGM)** logic ensures the system is "indestructible" against Gamescope updates.

The launcher does not have a hardcoded list of allowed flags. It reads the `flags`: list from your YAML and injects them directly into the command line.

* **Find a new flag**: Check `gamescope --help` for new features or the provided `gamescope.example`

* **Add it**: Simply add a new line to your `flags`: list in `config.yaml`.

* **Instant Support**: Upon the next boot, the new feature is active without any script updates.

---

> [!TIP]
> **Don't struggle with manual file paths!**
> All configuration templates and active files are centrally managed within the GUI. For a full walkthrough on how to use the editor and the dry-run feature, check out the:
>
> 🔍 **[SteamMachine-DIY Control Center Guide](https://github.com/dlucca1986/SteamMachine-DIY/wiki/SteamMachine-DIY-Control-Center)**.

---
**[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)**.