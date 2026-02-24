[![Version](https://img.shields.io/badge/Version-1.0.0-blue.svg)](https://github.com/dlucca1986/SteamMachine-DIY)
[![Code Style: PEP8](https://img.shields.io/badge/Code%20Style-PEP8-brightgreen.svg)](https://www.python.org/dev/peps/pep-0008/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Drivers](https://img.shields.io/badge/Drivers-Full%20Open--Source-orange.svg)](#)
[![Scope](https://img.shields.io/badge/Scope-Per--Game%20Profiling-green.svg)](#)

This page provides a technical breakdown of the Game Discovery Engine (sdy.py). This Python-based proxy wrapper intercepts game launches to inject custom environments and configurations dynamically, removing the need for manual launch options within the Steam UI.

---

## 🧠 How it Works (The Discovery Logic)

In a DIY Steam Machine, customizing launch options (like MangoHud, GameMode, or specific Proton flags) for every game is inefficient. `sdy` solves this by implementing **Identity & Ancestry-Based Discovery**. When you run `sdy %command%`, the script performs a multi-step search in `~/.config/steamos_diy/games.d/`:

1.  **By Steam AppID**: It checks the `SteamAppId` environment variable and looks for a YAML containing `STEAM_APPID: [ID]`.
2.  **The Discovery Loop (Climbing Logic)**: If no AppID is matched, the engine identifies the executable's path and initiates an upward search (up to 3 directory levels). It looks for a `.yaml` file matching:
    * **The Executable Name**: e.g., `Cyberpunk2077.yaml`.
    * **The Parent Folder Name**: Crucial for games with generic launchers (like `start.exe`). It resolves the title by inspecting the directory containing the binary.
3.  **Noise Filtering**: The engine is designed to ignore generic "noise" folders like `bin`, `x64`, `dist`, or `common` during the climb.

---

## 🛠️ Profile Merging & Hierarchy

`sdy.py` doesn't just apply a game profile; it **merges** it using a cascading priority system (similar to CSS):

* **Level 1: System Defaults (SSoT)**: Loads `/etc/default/steamos_diy.conf`.
* **Level 2: Global User Manifesto**: Loads the global `env_vars` from `~/.config/steamos_diy/config.yaml`.
* **Level 3: Game-Specific Profile**: Loads the specific `.yaml` from `games.d/`. This layer has the highest priority and overwrites previous levels.

### Variable Mapping
| Variable | Function | Example Usage |
| :--- | :--- | :--- |
| `GAME_WRAPPER` | Prefixes the execution command. | `gamemoderun mangohud` |
| `GAME_EXTRA_ARGS`| Appends flags to the end of the command. | `-skipintro -vulkan` |
| `env_vars` | A dictionary of environment variables. | `PROTON_NO_ESYNC: 1` |

---

## 🛡️ Atomic Execution & Safety

To ensure 100% compatibility with complex Steam/Proton arguments, `sdy` utilizes Python's `shlex` and `os.execvpe` to reconstruct the command line:

```python
# The engine builds the final command as a clean list
full_cmd = shlex.split(str(wrapper)) if wrapper else []
full_cmd.extend(raw_args)
if extra:
    full_cmd.extend(shlex.split(str(extra)))

# Atomic execution handing over the process to the OS
os.execvpe(executable, full_cmd, os.environ)
```

**YAML Resilience & Safety**

The engine implements a **Resilient YAML Loader** to ensure system stability. Before applying any configuration, `sdy` performs a safe parse: if a user makes a typo or a syntax error in a game-specific `.yaml` file, the `load_yaml_safe` function catches the exception, logs a `YAML_PARSE_ERR` warning, and automatically falls back to global defaults. This prevents the game launch from crashing even in the presence of corrupted or malformed configuration files.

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

To verify if `sdy` has correctly identified your game and applied the right config, check the centralized log via the **Control Center** or the system journal.

**Real-world Log Example:**
`STEAM: Profile via AppID [1091500] -> cyberpunk.yaml`
`STEAM: EXEC: mangohud gamemoderun Cyberpunk2077...`

| Log Component | Description |
| :--- | :--- |
| `STEAM` | The primary tag for game discovery and launch events. |
| `Profile via AppID` | Indicates a successful match using the Steam AppID. |
| `Profile Loaded by Name`| Indicates a match found via Executable or Folder name climbing. |
| `EXEC` | Shows the final command being executed, including wrappers and extra arguments. |

> [!TIP]
> If a profile is not found after the 3-level directory climb, the script will skip the "Profile Loaded" message and proceed using only the global environment variables defined in `config.yaml`.

---
⬅️ [Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)