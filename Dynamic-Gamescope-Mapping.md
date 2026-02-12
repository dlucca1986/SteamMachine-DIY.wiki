[![Version](https://img.shields.io/badge/Version-1.0.0-green.svg)](https://github.com/dlucca1986/SteamMachine-DIY)
[![Logic](https://img.shields.io/badge/Logic-SSOTH%20Driven-blue.svg)](#)
[![Complexity](https://img.shields.io/badge/Complexity-KISS%20Design-orange.svg)](#)

This page provides a practical guide to the SteamMachine-DIY configuration system. It explains how to use the Global Config for system-wide behavior and Per-Game Overrides to fine-tune your gaming experience.

---

## 🌎 1. Global System Config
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

## 🎮 2. Universal Game Wrapper (sdy)
**Path:** `~/.config/steamOs/games/[GameName].conf`

While the Global Config handles the "window", `sdy` handles the **execution**. If you want a specific game to use MangoHud or a different Proton argument, you create a file here.

### Available Variables:
1.  **`GAME_WRAPPER`**: Commands that run *before* the game.
    * *Example:* `GAME_WRAPPER="gamemoderun mangohud"`
2.  **`GAME_EXTRA_ARGS`**: Arguments added *after* the game executable.
    * *Example:* `GAME_EXTRA_ARGS="-novid -high"`

---

## 📝 Configuration Templates (Reference)

### Global Config Reference (`config`)
```bash
# --- OUTPUT & RESOLUTION ---
GS_output_width="1920"
GS_output_height="1080"
GS_nested_refresh="144"
GS_filter="fsr"
GS_sharpness="5"

# --- FEATURES ---
GS_rt=1                # Realtime Scheduling
GS_mangoapp=1          # MangoHud
GS_adaptive_sync=1     # VRR
GS_immediate_flips=1   # Lower Latency (Tearing)