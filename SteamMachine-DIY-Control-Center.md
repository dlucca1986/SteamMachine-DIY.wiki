# 🎛️ Control Center (Dashboard)

[![Version](https://img.shields.io/badge/Version-1.0.0-green.svg)](https://github.com/dlucca1986/SteamMachine-DIY)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Function](https://img.shields.io/badge/Function-System%20Management-orange.svg)](#)

This manual provides a technical breakdown of the **Control Center** (`steamos-diy-control`), a **PyQt6** dashboard that provides a high-level interface to manage system configurations, hardware diagnostics, and game-specific profiles without ever needing to open a terminal.

---

## 🏗️ SSoT-Native Architecture

The dashboard is a direct GUI reflection of the **Single Source of Truth**. Instead of using hardcoded paths, it dynamically queries the master configuration:

1.  **Identity Bootstrap**: Upon startup, it reads `/etc/default/steamos_diy.conf` to resolve paths for YAML configs, game overrides, and binary handlers.
2.  **YAML Intelligence**: Unlike standard parsers, the Control Center uses a **Round-Trip YAML engine** (`ruamel.yaml`). This ensures that when you save changes via the GUI, your manual comments, indentation, and formatting in the config files are **preserved**.

---

## 📂 Deep Dive: Tab Functionality

### 1. Global Options (Primary System Config)
This tab acts as the centralized editor for the main `config.yaml` file. It utilizes the **Round-Trip YAML** engine to ensure that user comments and specific document formatting are preserved during the save process.

* **Round-Trip YAML Logic**: Powered by `ruamel.yaml`, this system allows the GUI to modify specific keys while respecting the original file's structure and manual annotations.
* **Visual Syntax Guard**: Employs a `YAMLHighlighter` for real-time feedback. If the YAML structure is broken, the `_highlight_error_line` method paints the background of the offending line in **Red** and the immediate scope in **Orange**.
* **Action Buttons**:
    * **Save Configuration**: Triggers `save_config()`. It validates the syntax; if correct, it performs an atomic write to disk.
    * **Load Template**: Triggers `load_template()`. It fetches the factory-default template from `/etc/default/steamos_diy.conf` to overwrite or recover settings.
    * **Refresh**: Triggers `load_config()`. Discards unsaved GUI changes and reloads the current state from the filesystem.
    * **Open Wiki**: Triggers `open_wiki()`. Uses `QDesktopServices` to open the GitHub documentation URL in the system's default browser.

---

### 2. Game Overrides (Per-AppID Tuning)
This tab targets individual game configurations stored in the `games.d` directory. It allows users to create bespoke environments for specific Steam titles without affecting global settings.

* **Dynamic Discovery**: A `QComboBox` (Dropdown) scours the configuration directory for both `.yaml` and legacy `.conf` files. 
* **Action Buttons**:
    * **Load Profile**: Triggers `load_game_config()`. It joins the selected filename with the system path and populates the editor with the game-specific YAML.
    * **Save Override**: Triggers `save_game_config()`. It commits the editor’s content to the specific file corresponding to the selected game profile.

---

### 3. Maintenance (System Stats & Recovery)
This tab provides a read-only telemetry dashboard and handles high-risk filesystem operations through asynchronous workers.

* **Hardware Telemetry**: A `QTimer` refreshes the `update_telemetry()` method every 3 seconds to display:
    * **Kernel**: Current running version via `uname -r`.
    * **CPU**: Model name extracted from `/proc/cpuinfo`.
    * **GPU**: Active vendor and device model parsed via `glxinfo`.
    * **Memory**: Real-time Total vs. Used RAM in MB.
* **Asynchronous Workers**: To prevent the interface from freezing, backup and restore tasks are executed in separate daemon threads.
* **Action Buttons**:
    * **Create Backup**: Triggers `run_backup()`. It executes a `tar -czf` command in the background to archive the configuration ecosystem into a `.tar.gz` file.
    * **Restore from Archive**: Triggers `run_restore()`. It opens a file browser and uses `pkexec` (elevated privileges) to run the `restore.py` worker script for re-aligning system shims.

---

### 4. Diagnostics (Journal Analysis & Search)
The final tab is a post-mortem troubleshooting tool. It provides a static snapshot of the system logs for deep inspection.

* **Snapshot Loading**: Triggers `load_logs()` whenever the tab is selected. It executes `journalctl -u steamos_diy.service` to pull the most recent session history.
* **Advanced Regex Search**: Features a dedicated search bar and a "Match Case" toggle. The `search_logs()` method uses `QRegularExpression` to highlight every match within the log buffer instantly.
* **Semantic Color Palette**:
    * **Red**: Identifies `ERROR:` and `CRITICAL:` tags.
    * **Orange**: Flags `WARNING:` and `DEBUG:` tags.
    * **Cyan**: Highlights project metadata like `CORE:`, `STEAM:`, and `SYSTEM:`.
* **Action Buttons**:
    * **Refresh Logs**: Re-executes the journal query to update the view with the latest system events.
    * **Clear View**: Purges the text buffer using `log_display.clear()` to start a fresh analysis.

---

## 🛠️ Method & Button Mapping Table

| Tab Index | Button Label | Connected Method | Technical Result |
| :--- | :--- | :--- | :--- |
| **0** | **Save Configuration** | `save_config` | YAML Validation + Atomic Save |
| **0** | **Load Template** | `load_template` | Template String Injection |
| **0** | **Refresh** | `load_config` | File Re-read |
| **0** | **Open Wiki** | `open_wiki` | External URL Launch |
| **1** | **Load Profile** | `load_game_config` | Targeted File Loading |
| **1** | **Save Override** | `save_game_config` | Per-Game Profile Write |
| **2** | **Create Backup** | `run_backup` | Threaded Tar Compression |
| **2** | **Restore from Archive** | `run_restore` | Privileged `pkexec` Restore |
| **3** | **Refresh Logs** | `load_logs` | Systemd Journal Snapshot |
| **3** | **Clear View** | `clear_logs` | Buffer Purge |

---

## 🛠️ Internal Logic: The Round-Trip Engine

The Control Center implements a sophisticated saving logic to ensure the user's manual edits aren't lost:

```python
# The dashboard uses Round-Trip parsing to respect user comments
yaml_parser = YAML()
yaml_parser.preserve_quotes = True
yaml_parser.indent(mapping=2, sequence=4, offset=2)

# Logic: Load -> Modify specific keys -> Dump back to file
data = yaml_parser.load(current_text)
# ... modifications ...
yaml_parser.dump(data, file_stream)
```

---

## 📊 Troubleshooting Workflow

| Goal | Recommended Action |
| :--- | :--- |
| **Debug a Crash** | Open the **Diagnostics** tab and search for `ERROR:` or `CORE:` tags to identify where the session failed. |
| **Verify Configuration** | Use the **Global Options** tab; the editor will highlight syntax errors in red and orange if the YAML is invalid. |
| **Real-time Monitoring** | Run `journalctl -u steamos_diy.service -f` in a terminal to watch the Live Session Manager output. |
| **System Recovery** | If binary shims or links are broken, use the **Restore from Archive** tool in the Maintenance tab. |
| **Game Specific Profile** | Use the **Game Overrides** tab to create or edit `.yaml` profiles for specific Steam AppIDs. |


---
[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)