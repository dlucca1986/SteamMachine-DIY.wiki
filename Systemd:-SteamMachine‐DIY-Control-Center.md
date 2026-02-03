# 📖 SteamMachine-DIY Control Center: The Definitive User Manual

This manual provides a meticulous breakdown of the **Control Center** (`steamos-diy-control`), a PyQt6-based orchestration tool designed to manage the SteamMachine-DIY ecosystem. 

---

## 📺 Tab 1: Gamescope (Global Compositor Settings)
**Purpose**: Manages the master environment variables and Gamescope arguments that dictate how the session renders on your display.

* **Editor Logic**: This tab directly modifies `/etc/default/steamos-diy`. 
* **Smart Features**:
    * **Syntax Highlighting**: Variables (keys) are **Bold/Accent**, numbers are **Bold**, and comments (`#`) are *Italicized Gray*. This helps prevent syntax errors like missing `=` signs.
    * **Autocomplete**: Pressing keys triggers a suggestion list for common Gamescope flags (e.g., `fsr`, `sharpness`, `fps-limit`).
* **Safety Operations**:
    * **Open Example**: If you've corrupted your config, click this. It loads a **Read-Only** view of `config.example`. You can use this to reference the default "Safe Mode" settings.
    * **Back to Config**: Reverts the view to your active editable configuration.
* **Save Action**: Clicking **"Save Main Config"** requires write permissions to the config directory. Once saved, these settings are loaded by the system during the next Gamescope initialization.

---

## 🎮 Tab 2: Sdy Config (Per-Game Tuning)
**Purpose**: Handles the "Injection Logic" for individual games using the `sdy` wrapper.

1.  **Game Selection**:
    * **Sidebar List**: Displays all `.conf` files found in `~/.config/steamos-diy/games/`.
    * **Target Last Game**: This is a precision tool. It parses `console-linux.txt` for the `SDY_REATTIVO_START` tag to identify exactly which game Steam just attempted to run, saving you from scrolling through hundreds of IDs.
2.  **Editing Interface**:
    * **Open Example**: Loads `sdy.example`. Essential for learning how to structure `GAME_PRE_COMMAND` (for tools like Gamemode/MangoHud) and `GAME_ARGS` (for engine-specific flags like `-vulkan`).
3.  **Persistence**: 
    * **Save Game Config**: Writes the buffer to the specific `[AppID].conf`. The changes are instantaneous for the next launch of that specific game.

---

## 📊 Tab 3: System Info (Hardware Audit & Audit)
**Purpose**: Provides a real-time diagnostic snapshot of the underlying hardware and software stack.

* **Software Column**:
    * **OS/Kernel**: Displays the exact distribution and kernel version.
    * **Session**: Crucial for debugging—it confirms if you are actually running in a **Wayland** session (required for Gamescope).
* **Hardware Column**:
    * **CPU/GPU**: Identifies the silicon currently in use.
    * **Memory Usage**: Updates every **3 seconds** (via `QTimer`). It shows `Used / Total` RAM, helping you spot if a background process is choking the system.
* **Detailed PCI Devices**: A raw dump of `lspci -vnn`. It specifically filters for **VGA, Audio, and Network** controllers. Use this to verify if the correct kernel drivers (e.g., `amdgpu`) are bound to your hardware.

---

## ⌨️ Tab 4: Console (Agnostic Shell Bridge)
**Purpose**: A native terminal emulator embedded in the GUI to allow system maintenance without switching to Desktop Mode.

* **Interactive Input**: The input field supports any standard Bash/Zsh command.
* **Visual Feedback**:
    * Shows a native-style prompt: `user@hostname:~$`.
    * **Ansi Stripping**: The output automatically removes messy terminal color codes to ensure the log remains readable within the UI.
* **Bridge Feature**:
    * **Open External Terminal**: If you need advanced features like Tab-completion or nano/vim, this button searches for and launches the system's native terminal (Konsole, GNOME Terminal, etc.).

---

## 📋 Tab 5: System Logs (The Diagnostic Console)
**Purpose**: Centralized viewer for the project's global log file (`/var/log/steamos-diy.log`).

* **Log Highlighting (The Detective)**:
    * 🔴 **Red**: `[ERROR]`, `CRITICAL`, or `FAILED`. If you see this, something broke.
    * 🟡 **Yellow**: `[Warn]` or `WARNING`. Performance might be degraded or a fallback was used.
    * 🔵 **Blue**: `[LAUNCH]`, `gamescope`, or `wlserver`. Indicates successful process initialization.
    * ⚪ **Gray**: Timestamps for chronological tracking.
* **Tools**:
    * **Filter**: A real-time search bar. Type a game ID or a keyword like "driver" to filter thousands of lines instantly.
    * **Copy All**: Copies the entire filtered log to the clipboard for easy sharing on GitHub or Discord.
    * **Clear Log**: Truncates the log file to 0 bytes—perfect for starting a "clean" test run.

---

## 💡 Pro-Tips for Power Users
* **The Watchdog**: If Gamescope fails to start, check Tab 5. The log will usually show exactly which "Expert Argument" caused the crash.
* **Path Synchronization**: The Control Center is "Agnostic." It reads `/etc/default/steamos-diy` on startup to find out where your logs and configs are stored. If you move your folders, update the Master Config first.
* **Keyboard Shortcuts**: In any editor tab, the standard `Ctrl+C`, `Ctrl+V`, and `Ctrl+Z` are fully supported for rapid configuration.

---
[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)