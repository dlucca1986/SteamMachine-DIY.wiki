[![Version](https://img.shields.io/badge/Version-1.0.0-blue.svg)](https://github.com/dlucca1986/SteamMachine-DIY)
[![Code Style: PEP8](https://img.shields.io/badge/Code%20Style-PEP8-brightgreen.svg)](https://www.python.org/dev/peps/pep-0008/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Drivers](https://img.shields.io/badge/Drivers-Full%20Open--Source-orange.svg)](#)
[![Scope](https://img.shields.io/badge/Function-System%20Management-orange.svg)](#)

This manual provides a technical breakdown of the **Control Center** (`steamos-diy-control`), a **PyQt6** dashboard that provides a high-level interface to manage system configurations, hardware diagnostics, and game-specific profiles without ever needing to open a terminal.

---

## 📂 UI Navigation & Tab Logic

### 1. Diagnostics (Tab Index 0)
The default tab for real-time monitoring and troubleshooting.
* **Component Filter**: Filters system journal messages by specific tags (`CORE`, `STEAM`, `SYSTEM`).
* **Log Sanitization**: Utilizes the `LogFilter` class to suppress repetitive messages and clean up timestamps, making the logs more readable.
* **Export**: Allows copying logs to the clipboard or exporting a comprehensive support file.

### 2. Maintenance (Tab Index 1)
Handles critical system-level operations.
* **System Management**:
    * **Switch to Steam**: Switches the boot session (Game Mode).
    * **Edit SSoT**: Opens `/etc/default/steamos_diy.conf` with root privileges via external editors (Kate/Kwrite).
    * **Clean Logs**: Executes a journal "vacuum" to reclaim disk space.
    * **Reboot**: Triggers an immediate system reboot.
* **Backup & Restore**: Manages the creation and restoration of configuration archives in `.tar.gz` format.

### 3. Global Options (Tab Index 2)
An advanced editor for global configuration (`config.yaml`).
* **YAML Editor**: Features line numbers and auto-indentation.
* **Syntax Highlighting**: Dynamic highlighting for keys, values, comments, and numbers.
* **Smart Validation**: Before saving, code is validated via `ruamel.yaml`. In case of error, the UI provides **dual-layer highlighting**:
    * **Red**: Marks the exact line where the parser failed.
    * **Orange**: Marks the preceding line, helping to identify root causes like unclosed quotes or indentation slips.
* **Beautify**: A function to automatically fix incorrect tabulations and spacing.

### 4. Game Overrides (Tab Index 3)
Management of per-game profiles (AppID).
* **Scan History**: Scans system logs from the last 24 hours to automatically identify recently launched games.
* **Auto-Profile**: Automatically generates a YAML template if no profile exists for the selected game.
* **Storage**: Saves configurations in the dedicated `games.d/` directory.

---

## 🛠️ Method Mapping Table

| Tab | Action | Method | Logic |
| :--- | :--- | :--- | :--- |
| **0** | Load Logs | `load_logs()` | `journalctl -u steamos_diy.service` |
| **1** | Clean Logs | `cleanup_logs_privileged()` | `pkexec journalctl --vacuum-time=1s` |
| **1** | Backup | `run_backup()` | Background Thread + `tar` |
| **2** | Save Config | `_atomic_save()` | YAML Validation + Atomic Write |
| **2** | Beautify | `beautify_yaml()` | `ruamel.yaml` round-trip fix |
| **3** | Scan Games | `refresh_detected_games()` | Regex parsing of `chdir` and `gameID` logs |

---

## 🎨 YAML Syntax Palette
* **Comments**: Grey (`#7f8c8d`)
* **Keys**: Blue (`#3498db`)
* **Strings**: Yellow (`#f1c40f`)
* **Numbers**: Orange (`#e67e22`)
* **Errors**: Red Background (`#e74c3c`)

---

## 🔍 Log Analysis Features
The diagnostics system provides a snapshot of system logs for deep inspection.

* **Snapshot Loading**: Triggers `load_logs()` whenever the tab is selected to pull the most recent session history.
* **Filtering**: The `LogFilter` identifies unique messages by stripping timestamps and PIDs, preventing UI clutter from repeating errors.
* **Semantic Color Palette**:
    * **Red**: Identifies `ERROR:` and `CRITICAL:` tags.
    * **Orange**: Flags `WARNING:` and `DEBUG:` tags.
    * **Cyan**: Highlights project metadata such as `CORE:`, `STEAM:`, and `SYSTEM:`.
* **Action Buttons**:
    * **Copy to Clipboard**: Copies the sanitized buffer for external sharing.
    * **Export Support Log**: Generates a diagnostic file for troubleshooting

## 🛠️ Internal Logic: The Round-Trip Engine

* **SSoT Sync**: On startup, the dashboard automatically injects variables from `/etc/default/steamos_diy.conf` into the application environment, ensuring the UI is always in sync with the system's "Single Source of Truth".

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