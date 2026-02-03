# 📖 SteamMachine-DIY Control Center: User Manual

The **Control Center** is your graphical cockpit. It allows you to manage system-wide settings, per-game optimizations, and diagnostics without ever touching a terminal. 

This guide explains how to use each tab of the application.

---

## 📺 Tab 1: Gamescope (Global Settings)
**Use this for:** Changing settings that affect the *entire* Steam session (e.g., TV resolution, global FSR, or HDR).

* **Smart Editing**: Type directly into the editor. It features **Autocompletion**: start typing `hd...` and it will suggest `hdr-enabled`.
* **The "Safety Net"**: Unsure about a setting? Click **"Open Example"**. This loads a reference template (`config.example`). You can copy-paste from the example to your active config.
* **Applying Changes**: Click **"Save Main Config"**. The app writes directly to `/etc/default/steamos-diy`. 
    * *Note: Most Gamescope changes require a session restart to take effect.*

---

## 🎮 Tab 2: Sdy Config (Per-Game Tuning)
**Use this for:** Fixing specific games (e.g., adding `-vulkan`, `-novid`, or enabling MangoHud for just one title).

1.  **Target Last Game**: Just closed a game and want to tweak it? Click this button. The app parses the Steam logs and automatically selects that game's profile for you.
2.  **Game List**: Select any `.conf` file from the sidebar. These are the profiles managed by the `sdy` wrapper.
3.  **Editing**: Modify your `GAME_PRE_COMMAND` (Equipment) or `GAME_ARGS` (Instructions) inside the editor.
4.  **Save**: Click **"Save Game Config"**. Changes apply the next time you launch the game from Steam.

---

## 📊 Tab 3: System Info (The Health Check)
**Use this for:** Verifying if your hardware and drivers are correctly recognized.

* **Software Snapshot**: Checks your Kernel version and verifies if the session is correctly running under "Gamescope".
* **Hardware Audit**: Displays your CPU and GPU models. 
* **Detailed PCI**: A deep dive into your VGA, Audio, and Network controllers (via `lspci`). Use this if you have no sound or driver issues.
* **Live Monitoring**: Check your **Memory Usage** in real-time to ensure your system isn't running out of RAM during heavy gaming.

---

## ⌨️ Tab 4: Console (Interactive Shell)
**Use this for:** Running quick system commands without opening a separate terminal window.

* **Native Bridge**: Type commands like `ls -la`, `htop`, or `vulkaninfo` directly into the input bar.
* **Visual Output**: The console supports clean text output and displays your `user@hostname` prompt.
* **External Access**: Need a full terminal features (like Tab-completion for files)? Click **"Open External Terminal"** to launch the system's native console (Konsole/GNOME Terminal).

---

## 📋 Tab 5: System Logs (The Detective)
**Use this for:** Troubleshooting crashes or performance issues.

* **Smart Highlighting**: Errors and Critical failures are automatically colored in **RED**. Launch events are **BLUE**.
* **Real-time Filter**: Type a keyword (like "failed", "error", or "amd") in the filter bar to isolate specific issues instantly.
* **Management**:
    * **Copy All**: Quickly copy the log to your clipboard to ask for help online.
    * **Clear Log**: Wipe the current log to start a fresh debugging session.

---

## 💡 Quick Tips
* **Colors Matter**: In the Logs tab, **Red** means a problem, **Yellow** is a warning, and **Blue** is a successful launch/info event.
* **Agnostic Design**: The Control Center automatically detects your username and paths. You don't need to configure it; it just works.
* **Sync**: Remember, the GUI and the text files are the same thing. Changing one updates the other.

---
[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)