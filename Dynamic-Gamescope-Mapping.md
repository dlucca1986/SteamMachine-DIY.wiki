[![Version](https://img.shields.io/badge/Version-1.0.0-blue.svg)](https://github.com/dlucca1986/SteamMachine-DIY)
[![Code Style: PEP8](https://img.shields.io/badge/Code%20Style-PEP8-brightgreen.svg)](https://www.python.org/dev/peps/pep-0008/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Logic](https://img.shields.io/badge/Logic-SSOTH%20Driven-blue.svg)](#)


This page provides a practical guide to the **SteamMachine-DIY** configuration system. It explains how to use the Global `config` for system-wide behavior and "`Your_game.conf`" to fine-tune your gaming experience.

---

## 🌎 Global System Config
**Path:** `~/.config/steamOs/config`

This is the heart of your customization. It uses the **GS_ (Gamescope)** prefix to inject parameters directly into the compositor.

### Key Parameter Groups:
* **Resolution**: Use `GS_output_width` and `GS_output_height` to match your monitor.
* **Performance**: `GS_rt=1` enables Realtime scheduling; `GS_mangoapp=1` enables the overlay.
* **Visuals**: `GS_filter="fsr"` and `GS_sharpness` allow you to use AMD FidelityFX on any game.

#### 💡 The Transformation Rule
The launcher automatically converts `GS_variable_name="value"` into `--variable-name value`. 
*Example:* `GS_max_scale="2"` becomes `--max-scale 2`.

---

## 🎮 Universal Game Wrapper (sdy)
**Path:** `~/.config/steamOs/games/[GameName].conf`

While the Global Config handles the "window", `sdy` handles the **execution**. If you want a specific game to use MangoHud or a different Proton argument, you create a file here.

### Available Variables:
1.  **`GAME_WRAPPER`**: Commands that run *before* the game.
    * *Example:* `GAME_WRAPPER="gamemoderun mangohud"`
2.  **`GAME_EXTRA_ARGS`**: Arguments added *after* the game executable.
    * *Example:* `GAME_EXTRA_ARGS="-novid -high"`

---

## 📝 Configuration Templates (Reference)

### Global Config Reference (`config.example`)
```bash
# =============================================================================
# PROJECT:      SteamMachine-DIY - Dynamic Configuration Examples
# VERSION:      1.0.0
# DESCRIPTION:  Configuration Examples.
# PHILOSOPHY:   KISS (Keep It Simple, Stupid)
# REPOSITORY:   https://github.com/dlucca1986/SteamMachine-DIY
# PATH:         $HOME/.config/steamOs/config.example
# LICENSE:      MIT
# =============================================================================
# --- [ 🟢 HOW TO EDIT ] ---
# 1. GS_variable=1 (Enable flag) / 0 (Disable) or "value".
# 2. GS_ variables are auto-converted to flags (e.g., GS_rt -> --rt).
# 3. Variables with 'export' are for System Environment or SDY wrapper.
# =============================================================================

# --- [ 1. SYSTEM & ENVIRONMENT ] ---
export INTEL_DEBUG="noccs"
export STEAM_GAMESCOPE_VRR_SUPPORTED=1
export CHECK_INTERVAL=1

# --- [ 2. GLOBAL GAME DEFAULTS (SDY) ] ---
# Used by the 'sdy' wrapper for every game launched.
export GAME_WRAPPER="gamemoderun"
export GAME_EXTRA_ARGS=""

# --- [ 3. OUTPUT & RESOLUTION ] ---
# ✅ CORRECT SYNTAX: GS_variable=value
GS_output_width=1366             # -W (Output resolution)
GS_output_height=768             # -H
GS_nested_width=""               # -w (Game resolution)
GS_nested_height=""              # -h
GS_scaler="fit"                  # -S (auto, integer, fit, fill, stretch)
GS_filter="linear"               # -F (linear, nearest, fsr, nis, pixel)
GS_sharpness=2                   # --sharpness (0 to 20)

# --- [ 4. CORE FEATURES (1=On, 0=Off) ] ---
# ✅ CORRECT SYNTAX: GS_variable=1 or 0
GS_rt=1                          # --rt (Realtime scheduling)
GS_mangoapp=0                    # --mangoapp (Performance overlay)
GS_adaptive_sync=1               # --adaptive-sync (VRR)
GS_immediate_flips=1             # --immediate-flips (Tearing)
GS_xwayland_count=2              # --xwayland-count

# --- [ 5. DISPLAY & ORIENTATION ] ---
GS_borderless=0                  # -b
GS_fullscreen=1                  # -f
# GS_force_orientation="normal"  # --force-orientation (left, right, normal)

# --- [ 6. BACKEND & ADVANCED ] ---
GS_backend="auto"                # --backend (auto, drm, sdl, wayland)

# =============================================================================
# --- [ 📘 DOCUMENTATION & SYNTAX RULES ] ---
# =============================================================================

# 1. THE '#' SYMBOL (Commenting)
# -----------------------------------------------------------------------------
# In this SSOTH system, the '#' at the start of a line serves two purposes:
# - Bash ignores the line (it isn't loaded into memory).
# - The Launcher's 'grep' ignores it. If you comment out a GS_ variable,
#   that specific flag will be COMPLETELY REMOVED from the Gamescope command.

# 2. VARIABLE MAPPING (How the command is built)
# -----------------------------------------------------------------------------
# The launcher automatically transforms GS_ variables into CLI flags:
# - If value is 1: Becomes a standalone flag (GS_rt=1 -> --rt)
# - If value is a string: Becomes flag + value (GS_scaler="fit" -> --scaler fit)
# - If value is 0 or empty: The flag is skipped entirely.

# 3. COMMON SYNTAX ERRORS (Avoid these!)
# -----------------------------------------------------------------------------
# BASH IS VERY STRICT ABOUT SPACES.

# ❌ WRONG (Spaces around '='):
# export CHECK_INTERVAL = 1
# GS_rt = 1

# ✅ CORRECT (No spaces):
# export CHECK_INTERVAL=1
# GS_rt=1

# ❌ WRONG (Missing quotes for strings with spaces):
# export GAME_WRAPPER=mangohud --version

# ✅ CORRECT (Use quotes for strings):
# export GAME_WRAPPER="mangohud --version"

# 4. EXPORT VS. REGULAR VARIABLES
# -----------------------------------------------------------------------------
# - Use 'export' for variables that need to be "seen" by other programs
#   (like Steam, Intel drivers, or the sdy script).
# - Do NOT use 'export' for GS_ variables. The launcher reads them directly
#   from the file text to build the Gamescope command string.

# 5. Based on the settings above, your command will look like this:
# ------------------------------------------------------------------------------
gamescope -e -f --output-width 1366 --output-height 768 --scaler fit --filter linear --sharpness 2 --rt --adaptive-sync --immediate-flips --xwayland-count 2 --backend auto -- steam

# --- END OF EXAMPLES ---
```

### Game Configuration (Overrides Global Defaults) (`game.example`)
```bash
# =============================================================================
# PROJECT:      SteamMachine-DIY - Game Override Examples
# VERSION:      1.0.0
# DESCRIPTION:  Specific Game Configuration (Overrides Global Defaults)
# PHILOSOPHY:   KISS (Keep It Simple, Stupid)
# REPOSITORY:   https://github.com/dlucca1986/SteamMachine-DIY
# FILE_PATH:         $HOME/.config/steamOs/game.example
# GAMES_PATH:        $HOME/.config/steamOs/games/[GameName].conf
# LICENSE:      MIT
# =============================================================================

# --- [ 🟢 HOW TO EDIT ] ---
# 1. NO SPACES around '='! (e.g., GAME_WRAPPER="mangohud" is OK).
# 2. These settings OVERRIDE the Global defaults in your main config.
# 3. Use '#' to disable a setting and fallback to Global.
# =============================================================================

# --- [ 1. GAME WRAPPER ] ---
# Overrides: export GAME_WRAPPER (default is usually gamemoderun)
# This runs BEFORE the game executable.
# -----------------------------------------------------------------------------
# EXAMPLE: Use "Your_Option" for this specific game
GAME_WRAPPER=""

# EXAMPLE: Run without any wrapper (empty)
# GAME_WRAPPER=""


# --- [ 2. EXTRA ARGUMENTS ] ---
# Overrides: export GAME_EXTRA_ARGS
# These options are added AFTER the game executable.
# -----------------------------------------------------------------------------
# EXAMPLE: Use "Your_Argument" for this specific game
GAME_EXTRA_ARGS=""

# ⚠️ NOTE:
# Do not add '--' here; the system handles the execution chain.
# -----------------------------------------------------------------------------


# --- [ 💡 FALLBACK LOGIC ] ---
# If these variables are commented out or missing, SDY will
# automatically use the Global values from your Main config file.
# -----------------------------------------------------------------------------

# --- END OF EXAMPLES ---
```

---

## 🚀 Future-Proof & Extensible Design

The power of the **DGM (Dynamic Gamescope Mapping)** engine lies in its ability to adapt without changing a single line of script code. 

### 📚 Based on `gamescope --help`
Every single option available in the official `gamescope` binary is supported by SteamMachine-DIY. The launcher doesn't have a list of "allowed" flags; instead, it dynamically interprets anything you write in the config.

### 🆕 How to add New/Future Options

If a new version of Gamescope introduces a feature, you can implement it yourself instantly without waiting for a project update:

1. **Check the Flag**: Run `gamescope --help` in a terminal to see the new flag name.
2. **Map the Variable**: Create a new entry in your config using the `GS_` prefix and replacing any hyphens with underscores.
    * **Example (Flag/Switch)**: If the flag is `--new-feature`, add `GS_new_feature=1` to your config.
    * **Example (Value/Argument)**: If the flag is `--new-feature`, add `GS_new_feature="value"` to your config.
3. **Automatic Recognition**: At the next boot, the launcher will automatically detect `GS_new_feature`, convert it back to `--new-feature`, and inject it into the session.

> [!IMPORTANT]
> This makes SteamMachine-DIY **indestructible** against Gamescope updates.
> As long as you follow the `GS_` naming convention (replacing hyphens with underscores), any future parameter will work out-of-the-box.

---

## 🛠️ Management via Control Center

Managing configuration files manually is supported, but the **SteamMachine-DIY Control Center** provides a much more intuitive experience.

### 💡 The Template System (.example)
Inside the Control Center, you don't need to remember the syntax. Every configuration tab includes a **Template View**:
* **Dynamic Recovery**: You can view the original `.example` files directly next to your active configuration.
* **One-Click Edit**: Modify your `GS_` variables and `sdy` overrides with real-time **Syntax Highlighting**.
* **Dry Run**: Test your changes immediately to see how they translate into Gamescope flags before applying them.

> [!TIP]
> **Don't struggle with manual file paths!**
> All configuration templates and active files are centrally managed within the GUI. For a full walkthrough on how to use the editor and the dry-run feature, check out the:
>
> 🔍 **[SteamMachine-DIY Control Center Guide](https://github.com/dlucca1986/SteamMachine-DIY/wiki/SteamMachine%E2%80%90DIY-Control-Center)**

---
[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)