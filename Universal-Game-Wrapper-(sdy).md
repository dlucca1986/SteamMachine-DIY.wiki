[![Version](https://img.shields.io/badge/Version-1.0.0-blue.svg)](https://github.com/dlucca1986/SteamMachine-DIY)
[![Code Style: PEP8](https://img.shields.io/badge/Code%20Style-PEP8-brightgreen.svg)](https://www.python.org/dev/peps/pep-0008/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Drivers](https://img.shields.io/badge/Drivers-Full%20Open--Source-orange.svg)](#)
[![Scope](https://img.shields.io/badge/Scope-Per--Game%20Profiling-green.svg)](#)

This page provides a detailed overview of the **intelligent game discovery system**. The `sdy` binary is a sophisticated **proxy wrapper** designed to intercept game launches and inject custom environments dynamically, eliminating the need for manual launch options in Steam.

---

## 🧠 Core Philosophy: "Zero-Touch" Configuration

In a standard DIY Steam Machine, customizing launch options (like MangoHud, GameMode, or specific Proton flags) for hundreds of games is a maintenance nightmare. `sdy` solves this by implementing an **Ancestry-Based Discovery** logic. Instead of the user manually linking a config, `sdy` "climbs" the directory tree to identify the game and apply the correct profile.

---

## 🛠️ Technical Workflow


### 1. The Discovery Loop (Climbing Logic)
When a game is launched via Steam, `sdy` intercepts the call, identifies the executable's path, and starts an upward search (up to 3 directory levels). It looks for a `.conf` file in `${GAMES_CONF_DIR}` that matches:
1.  **The Executable Name**: e.g., `Cyberpunk2077.conf`.
2.  **The Parent Folder Name**: Crucial for games with generic launchers like `start.exe` or `run.sh`. It will resolve `TheWitcher3.conf` by looking at the directory name containing the binary.

### 2. Intelligent Identification & Noise Filtering
The engine is designed to ignore generic "noise" folders. If the search hits directories like `bin`, `x64`, `dist`, or `common`, it discards them and continues climbing until it finds a unique **Game ID**. This ensures that configurations are tied to the game title, not the technical subfolder.

### 3. Hierarchical Override System
`sdy` applies settings in a cascading priority (similar to CSS):
* **Level 1: System Defaults**: Loads the SSOTH Master Config (`/etc/default/steamos-diy`).
* **Level 2: Global User Defaults**: Loads `~/.config/steamOs/config` (e.g., globally enabling `gamemoderun`).
* **Level 3: Game-Specific Profile**: If a specific `.conf` is found, it is sourced last, allowing per-game overrides of wrappers or arguments.

---

## 📂 Variable Mapping

| Variable | Function | Example Usage |
| :--- | :--- | :--- |
| `GAME_WRAPPER` | Prefixes the execution command. | `gamemoderun mangohud` |
| `GAME_EXTRA_ARGS`| Appends flags to the end of the command. | `-skipintro -vulkan` |
| `GAME_ID` | The identified name of the game for logging. | `ELDEN RING` |

---

## 🔍 Code Logic Deep-Dive

### **Atomic Argument Reconstruction**
To ensure 100% compatibility with complex Steam/Proton arguments, `sdy` reconstructs the command line array. This ensures that the wrapper is placed at the beginning and the extra arguments at the end, without breaking the original path referencing:

```bash
# Separates the wrapper, original arguments, and extra flags
set -- "${@:1:$#-1}" "$REAL_PATH"
exec $FINAL_PRE "$@" $FINAL_ARGS
```
This logic ensures that the wrapper is placed at the beginning and the extra arguments at the end, without breaking the original path referencing required by the game engine.

**Syntax Safety Net**
Before sourcing any configuration file, sdy performs a dry-run syntax check: `bash -n "${SPECIFIC_CONF}"` If a user makes a typo in a game-specific `.conf`, the engine logs a warning and falls back to global defaults instead of crashing the game launch.

---

## 🛠️ Usage in Steam
To enable the wrapper for any game:

* Right-click the game in Steam ➔ **Properties**.

* In **Launch Options**, paste:

   ```bash
   sdy %command%
   ```
---

## 📊 Logging Output
To verify if `sdy` has correctly identified your game and applied the right config, check the centralized log.

**Real-world Log Example:**
`[2026-02-13 10:45:12] [SDY] START: Cyberpunk2077 | Conf: Cyberpunk2077.conf`

| Log Component | Description |
| :--- | :--- |
| `[SDY] START` | The official tag for game launch events. |
| `GAME_ID` | The identified name of the game (Executable or Folder). |
| `Conf` | The specific `.conf` file loaded (shows `NONE` if using globals only). |

> [!TIP]
> If the log shows `Conf: NONE`, it means the discovery engine reached the 3-level limit without finding a match. 

---
[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)