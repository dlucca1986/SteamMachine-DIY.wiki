[![Version](https://img.shields.io/badge/Version-1.0.0-green.svg)](https://github.com/dlucca1986/SteamMachine-DIY)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Launcher](https://img.shields.io/badge/Launcher-Session%20Supervisor-blue.svg)](#)

This page provides a detailed technical breakdown of the system supervisor.The `steamos-session-launch` is the intelligent heart of the project, operating as a **Persistent Session Loop** that ensures seamless, flicker-free transitions in a **Zero-DM** environment directly from TTY1.

---

## 🏗️ Deep Technical Architecture

### 1. SSOTH Master Initialization
The launcher relies on the **Single Source of Truth** (`/etc/default/steamos-diy`). Upon startup, it imports system-wide variables that define:
* **Identity**: `CONSOLE_USER` and `USER_ID` (to handle permissions and paths without hardcoding).
* **Environment**: Global log paths and session state file locations.
* **Resilience**: The script will refuse to start if the master config is missing, preventing "undefined state" boots.

### 2. Dynamic Gamescope Mapping (DGM) Engine
The script uses a **Reflective Variable Parser** to build the Gamescope command dynamically from `~/.config/steamOs/config`.

#### **The Transformation Logic**
The script iterates through every variable in the user config starting with `GS_` and applies the following rules:
* **Lowercase Conversion**: All variable names are converted to lowercase.
* **Underscore to Hyphen**: Underscores (`_`) are translated to hyphens (`-`) to match Gamescope's native argument syntax (e.g., `GS_max_scale` ➔ `--max-scale`).
* **Type Handling**:
    * **Booleans (`=1`)**: Translated to a standalone flag (e.g., `GS_wine_fullscreen=1` ➔ `--wine-fullscreen`).
    * **Values**: Translated to a flag followed by its value (e.g., `GS_r=144` ➔ `-r 144`).

> **Technical Note**: The use of `eval` for the final `LAUNCH_CMD` ensures that the dynamically constructed string of arguments is parsed correctly by the shell as individual parameters, preventing quote-nesting errors.

### 3. Atomic State Switching & Persistence
The launcher uses a fail-safe mechanism to manage session state:
* **The "Next Session" Logic**: It reads from `${NEXT_SESSION_FILE}`. If the file is missing or corrupted, it defaults to `steam`.
* **Atomic Writes**: By using `echo ... > file.tmp && mv file.tmp file`, the script guarantees that the filesystem operation is atomic. This prevents file corruption if a power loss occurs during a session switch.

---

## 🔄 Session Lifecycle Logic

The launcher manages what happens **after** a session ends, creating a controlled loop and handling **Session Persistence**:

### **Gaming Mode (Steam)**
1. Launches Steam via Gamescope using the DGM-assembled flags.
2. Upon a clean exit of Steam, the launcher **updates the state to `desktop`** and restarts the loop.
3. This creates the seamless "Exit to Desktop" flow as seen in SteamOS.

### **Desktop Mode (Plasma)**
1. Injects `PLASMA_ENV` variables and launches the Wayland session.
2. The script remains "idle" (waiting) as long as the Desktop environment is active.
3. **If you Logout**: The session ends normally, the script updates the state to `steam`, and the loop brings you back to Gaming Mode instantly.
4. **If you Reboot/Shutdown**: The system terminates the processes before the script can update the state file. Consequently, upon the next boot, the system returns to the **last active session** (Sticky Session persistence).

---

## 📂 Configuration Mapping (DGM Examples)

| User Variable | Gamescope Flag | Description |
| :--- | :--- | :--- |
| `GS_upscaler=fsr` | `--upscaler fsr` | Enables AMD FidelityFX™ Super Resolution. |
| `GS_filter_linear=1` | `--filter-linear` | Forces linear filtering for the compositor. |
| `GS_wine_fullscreen=1` | `--wine-fullscreen` | Optimizes window handling for Wine/Proton games. |
| `GS_r="144"` | `-r 144` | Sets the target refresh rate for the display. |

> [!TIP]
> **Master the GS_ Prefix:** To learn how to customize your resolution, filters, and performance flags, check out the:
>
> 🔍 **[Dynamic Gamescope Mapping Guide](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Dynamic-Gamescope-Mapping)**

---

## 🛡️ The Watchdog & Crash Recovery
The launcher acts as a **Process Supervisor**:
* **Duration Monitoring**: It records the unix timestamp before launching a session.
* **The 5-Second Rule**: If the session terminates in less than 5 seconds, it is flagged as a crash.
* **Visual Feedback**: Instead of a blinking cursor, `ssoth_banner` is triggered with a `CRASH` status, giving the user clear visual feedback that the system is attempting recovery.

---

## 📊 Logging & Diagnostics
Both `stdout` and `stderr` are redirected to the centralized log: `~/.config/steamOs/session.log`.

| Tag | Purpose |
| :--- | :--- |
| `[LAUNCHER]` | General loop activity and identity sourcing. |
| `[CONFIG]` | Logs the outcome of the DGM parser. |
| `[EXECUTION]` | Displays the final assembled Gamescope command line. |
| `[CRASH DETECTED]` | Logs watchdog triggers for premature exits. |

### 🛠️ Need Help Interpreting Logs?
If you see a `[CRASH DETECTED]` tag or the `[EXECUTION]` string looks incorrect, use these resources:

* 🆘 **[Troubleshooting Guide](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Troubleshooting)**
* 💡 **[Diagnostic Aliases](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Troubleshooting#2-diagnostic-aliases)**

---
⬅️ [Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)