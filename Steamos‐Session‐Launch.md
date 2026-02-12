# 🚀 Steamos-Session-Launch

> The `steamos-session-launch` is the intelligent supervisor of the entire system.
>
> It operates as a **Persistent Session Loop**, prioritizing the **Single Source of Truth (SSOTH)** architecture. It ensures seamless, flicker-free transitions in a **Zero-DM** (Display Manager-less) environment directly from TTY1.

---

## 🏗️ Technical Workflow

### 1. Master Initialization
The launcher starts by sourcing the **Global Master** `Config at /etc/default/steamos-diy`. Instead of relying on hardcoded paths, it dynamically builds the environment based on the `CONSOLE_USER` and `USER_ID`. This allows the same script to run on any Arch installation while maintaining a centralized logging and configuration structure.

### 2. Dynamic Gamescope Mapping (DGM)
One of the core innovations in this version is the Reflective Parser. The launcher no longer requires manual editing of command-line arguments.

* **Variable Detection**: It scans `~/.config/steamOs/config` for any variable starting with `GS_`.

* **Automatic Translation**: It converts shell variables into Gamescope flags (e.g., `GS_WINE_FULLSCREEN=1` becomes `--wine-fullscreen`).

* **Clean Logic**: This allows users to toggle HDR, FSR, or refresh rates globally just by editing a simple config file.

### 3. Atomic State Switching
To guarantee system integrity, the launcher manages the `next_session` state using **Atomic Writes**.

* **Corruption Proof**: By writing to a `.tmp` file and using the `mv` command (an atomic operation in Linux), we ensure that even a sudden power loss exactly during a session switch will never result in a corrupted or empty state file.

### 4. The 5-Second Watchdog (Crash Recovery)
To prevent "boot loops" or black screens, the launcher monitors the session duration:

* **The Threshold**: If Gamescope/Steam exits in **less than 5 seconds**.

* **Recovery**: It identifies a Critical Crash, logs the event, and triggers a visual recovery banner (`ssoth_banner "CRASH"`) before attempting a safe restart or fallback.

---

## 📂 Configuration Mapping (DGM Examples)
Settings defined in `~/.config/steamOs/config` are automatically mapped to Gamescope:

| User Variable | Gamescope Flag | Description |
| :--- | :--- | :--- |
| `GS_UPSCALER=fsr` | `--upscaler fsr` | Enables AMD FidelityFX™ Super Resolution. |
| `GS_FILTER_LINEAR=1` | `--filter-linear` | Forces linear filtering for the compositor. |
| `GS_WINE_FULLSCREEN=1` | `--wine-fullscreen` | Optimizes window handling for Wine/Proton games. |
| `GS_R="144"` | `-r 144` | Sets the target refresh rate for the display. |

---

## 📊 Logging & Diagnostics
All session activity is captured in `~/.config/steamOs/session.log.` The launcher provides detailed lifecycle tags:

* `[LAUNCHER]`: General loop activity and identity sourcing.

* `[CONFIG]`: Logs the outcome of the DGM parser and config sourcing.

* `[EXECUTION]`: Displays the final assembled Gamescope command line.

* `[CRASH DETECTED]`: Logs watchdog triggers when a session terminates prematurely.

---

⬅️ [Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)