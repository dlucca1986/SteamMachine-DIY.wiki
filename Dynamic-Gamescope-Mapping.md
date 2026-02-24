[![Version](https://img.shields.io/badge/Version-1.0.0-blue.svg)](https://github.com/dlucca1986/SteamMachine-DIY)
[![Code Style: PEP8](https://img.shields.io/badge/Code%20Style-PEP8-brightgreen.svg)](https://www.python.org/dev/peps/pep-0008/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)


# ⚙️ Configuration Guide (YAML Architecture)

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
**Path:** `~/.config/steamos_diy/games.d/[GameName].yaml`

While the Global Config handles the "window" (Gamescope), `sdy.py` handles the **individual game execution**. If a specific game needs unique environment variables or a different wrapper, create a profile here.



### Configuration Hierarchy
1.  **Inherit**: If a key is missing or commented out (`#`), the game uses the global value from `config.yaml`.
2.  **Override**: If defined here, it has higher priority and replaces the global setting for this specific game.
3.  **Disable**: Set a value to empty quotes `""` to turn off a global feature for this game only.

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
# Example: games.d/Cyberpunk2077.yaml

"GAME_WRAPPER": "mangohud gamemoderun"
"GAME_EXTRA_ARGS": "--skip-intro"

env_vars:
  "DXVK_HUD": "fps"
  "MANGOHUD_CONFIG": "cpu_temp,gpu_temp,fps"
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
> 🔍 **[SteamMachine-DIY Control Center Guide](https://github.com/dlucca1986/SteamMachine-DIY/wiki/SteamMachine%E2%80%90DIY-Control-Center)**

---
[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)