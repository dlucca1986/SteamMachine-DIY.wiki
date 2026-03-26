[![Version](https://img.shields.io/badge/Version-1.0.0-blue.svg)](https://github.com/dlucca1986/SteamMachine-DIY)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Session](https://img.shields.io/badge/Logic-Atomic%20State-orange.svg)](#)
[![Framework](https://img.shields.io/badge/Framework-SSoT%20Architecture-blue.svg)](#)

This page provides a deep dive into the **SteamMachine-DIY framework**. It explores the interaction between the centralized configuration, the atomic session management, and the compatibility layers that transform Arch Linux into a **high-performance gaming console**.

> [!IMPORTANT]
> **TESTING BRANCH ONLY:** This feature is currently available exclusively in the `testing` branch for validation.
>

---

## 🏗️ Core Responsibilities

### 1. Atomic State Management
To prevent data corruption during power loss or system crashes, the engine implements **Atomic Writes** via the `write_atomic()` function.
* **Mechanism**: Instead of overwriting a file directly, it creates a temporary `.tmp` file, flushes data to physical storage using `os.fsync()`, and then performs an atomic `replace()`.
* **Hardware Sync**: This ensures that even in the event of a sudden power failure, the `next_session` file remains valid and uncorrupted.
* **Efficiency**: The function compares new content with existing data before writing, significantly reducing unnecessary SSD wear.

### 2. SSoT Cache & Retrieval
The Single Source of Truth (`/etc/default/steamos_diy.conf`) is managed as a high-performance cache.
* **`load_ssot()`**: Reads the system configuration strictly **once** and injects it into both the environment variables and an internal cache (`_SSOT_CACHE`).
* **`get_ssot_var()`**: Provides safe, instantaneous access to variables with mandatory default fallbacks, eliminating redundant disk I/O.

---

## 📊 Standardized Feedback & Logging

The utilities provide a unified way for all components to communicate with the system and the user, ensuring a consistent experience across the CLI and GUI.

| Function | Output Target | Purpose |
| :--- | :--- | :--- |
| **`notify()`** | `/dev/tty1` | Instant visual feedback on the boot console (Direct TTY injection). |
| **`qlog()`** | `stdout` | Hierarchical logging (DEBUG to ERROR) for real-time monitoring. |
| **`jlog()`** | `systemd-journal` | Safe journal injection via `systemd-cat` to ensure logs persist across reboots. |

---

## 🛡️ Security & Environment Handlers

The engine manages the complex relationship between **Root privileges** and **User-space** configurations, allowing system-level scripts to interact safely with user data.

* **Identity Detection (`get_real_user`)**: Intelligently identifies the real user even when a script is executed via `sudo` or `pkexec`. This is crucial for correctly locating user-specific paths like `~/.config/steamos_diy/`.
* **Ownership Enforcement (`fix_ownership`)**: Recursively adjusts file permissions and ownership. This ensures that the Steam user always maintains read/write access to their game configurations, regardless of how they were created.
* **Process Spawning (`spawn_process`)**: Launches detached processes (like Steam or KDE logout) in new sessions, preventing "Zombie" processes and ensuring clean session transitions.

---

## 🛠️ Technical Implementation Details

### **Atomic Write Flow**
The logic follows a strict hardware-safety protocol to guarantee data integrity:
1.  **Check**: Compare new content with existing file (Skip if identical).
2.  **Prepare**: Open `filename.tmp`.
3.  **Flush**: Execute `file.flush()` to clear software buffers.
4.  **Sync**: Execute `os.fsync()` to force the kernel to write data to the physical disk.
5.  **Commit**: Execute `os.replace()` for an atomic pointer swap at the filesystem level.

### **TTY Notification Logic**
The `notify()` function uses low-level ANSI escape codes (`\033[H\033[2J`) to clear the TTY1 console and render a clean status bar. This provides immediate visual feedback during session transitions (Steam to Desktop and vice versa), even when the graphical Display Manager is not yet active.

---

The SteamMachine-DIY framework operates as a **Unified Core Engine**. By centralizing critical logic into `utils.py`, the system achieves absolute consistency in logging, atomic state management, and high-performance execution across the entire ecosystem.

### Framework Dependencies

| Component | Status | Core Engine Integration |
| :--- | :--- | :--- |
| **`session_launch.py`** | **Core Dependent** | Uses `write_atomic` and kernel-level `proc.wait` for zero-overhead monitoring. |
| **`session_select.py`** | **Core Dependent** | Leverages `spawn_process` and `get_ssot_var` for synchronized session handovers. |
| **`sdy.py`** | **Core Dependent** | Utilizes `load_yaml_safe` and `apply_env_map` for zero-fork game execution. |
| **`backup_tool.py`** | **Core Dependent** | Relies on `get_real_user` and `fix_ownership` for surgical system snapshots. |
| **`restore.py`** | **Core Dependent** | Uses `check_root` and `get_ssot_var` to ensure safe, path-validated recovery. |
| **`Compatibility Shims`** | **Shim Layer** | Interceptors (`steamos_update`, etc.) using `jlog` for SteamOS emulation. |
| **`control_center.py`** | **UI Layer** | Independent PyQt6 interface to manage system configs and hardware diagnostics. |

---

### 🧩 Compatibility Shims (SteamOS Interceptors)
Located in `/usr/local/lib/steamos_diy/helpers/`, these scripts act as transparent compatibility layers for the Steam Client. They use `jlog` for standardized `systemd-journal` reporting:

* **`steamos_update.py`**: Intercepts OTA requests and forces **Exit 7**, signaling to Steam that the system is already up-to-date.
* **`jupiter_biosupdate.py` & `jupiter_dock_updater.py`**: Simulate successful firmware updates to prevent "Update Failed" loops in the UI.
* **`set_timezone.py`**: Intercepts timezone changes from the UI, logging the request while preserving host integrity.
* **`steamos_select_branch.py`**: Simulates release channel switching (Stable/Beta/Main) to satisfy the Steam Client's internal checks.

---

### 🛠️ Technical Synergy Details

* **Atomic Reliability**: Every script that modifies the system state (`launch`, `select`, `restore`) uses the `write_atomic` blueprint to prevent filesystem corruption.
* **SSoT Awareness**: The Single Source of Truth (`/etc/default/steamos_diy.conf`) is injected into the environment by all core scripts via `load_ssot()`, ensuring instant global updates.
* **Permission Enforcement**: The `get_real_user` and `fix_ownership` functions manage the complex relationship between **Root** operations and **User** configurations.
* **High-Efficiency Execution**: By using `spawn_process` and `os.execvpe` (Zero-Fork), the framework minimizes RAM footprint and eliminates zombie processes.

---
**[⬅️ Back to Project Navigation](https://github.com/dlucca1986/SteamMachine-DIY/wiki)**