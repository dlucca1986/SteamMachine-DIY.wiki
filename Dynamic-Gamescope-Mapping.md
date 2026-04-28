[![Version](https://img.shields.io/badge/Version-1.0.0-blue.svg)](https://github.com/dlucca1986/SteamMachine-DIY)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Configuration](https://img.shields.io/badge/Logic-Dynamic%20YAML-blue.svg)](#)
[![Engine](https://img.shields.io/badge/Engine-DGM%20Injection-orange.svg)](#)


This page provides a practical guide to the **SteamMachine-DIY** configuration system. Under the new Python-based engine, the system uses **YAML** files to manage global behavior and per-game overrides, ensuring a clean, readable, and error-resilient setup.

---

## 🌎 Global System Config
**Path:** `~/.config/steamos_diy/config.yaml`

This file defines the system-wide environment and the default behavior of the **Gamescope** compositor. It consists of two main sections: `env_vars` and `flags`.

### 1. Execution Control & Environment Variables (`env_vars`)
The system manages two types of configuration inputs:

* **Execution Prefixes (`GAME_WRAPPER`)**: Defined as a string, this value is prepended to the game command (e.g., `gamemoderun` or `mangohud`). It is used by `sdy.py` to wrap the process execution.
* **Environment Variables**: Key-value pairs (like `DXVK_HUD` or `MANGOHUD_CONFIG`) injected directly into the process environment before launch.

---

### 🛠️ Key Features
* **Prioritization & Merging**: `sdy.py` merges global settings from `config.yaml` with per-game overrides. If a game profile defines its own `GAME_WRAPPER`, it overrides the global default entirely.
* **Execution Transparency**: The system uses `os.execvpe` to replace the launcher process with the game process, ensuring that the `GAME_WRAPPER` command becomes the new parent of the game, maintaining a clean process tree.

### 2. Gamescope Flags (`flags`)
This is a **YAML List** that defines how Gamescope should render the session.
* **Resolution**: `-W 1920` and `-H 1080` (Output resolution).
* **Upscaling**: `-F fsr` (AMD FidelityFX) and `--sharpness 5`.
* **Performance**: `--rt` (Realtime scheduling) and `--immediate-flips` (Low latency/Tearing).

#### ⚠️ Essential Syntax Rule
In YAML, parameters and values must be enclosed in the **same set of quotes** to be parsed correctly by the launcher.
* ✅ **Correct**: `- "-F fsr"`
* ❌ **Wrong**: `- "-F" "fsr"` or `- -F -fsr`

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

## 🚀 Dynamic Argument Mapping (DGM)
The **DGM** engine maps **YAML** flags directly to the gamescope command line. This allows the system to support new `Gamescope`features without core script modifications.

* **Find a new flag**: Check `gamescope --help` for new features or the provided `gamescope.example`

* **Add it**: Simply add a new line to your `flags`: list in `config.yaml`.

* **Deploy**: The launcher applies the updated arguments on the next session start.

---

> [!TIP]
> **Don't struggle with manual file paths!**
> All configuration templates and active files are centrally managed within the GUI. For a full walkthrough on how to use the editor and the dry-run feature, check out the:
>
> 🔍 **[SteamMachine-DIY Control Center Guide](https://github.com/dlucca1986/SteamMachine-DIY/wiki/SteamMachine-DIY-Control-Center)**.

---
**[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)**.