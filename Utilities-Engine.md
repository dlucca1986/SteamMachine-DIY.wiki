[![Version](https://img.shields.io/badge/Version-1.7.5-blue.svg)](https://github.com/dlucca1986/SteamMachine-DIY)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Logic](https://img.shields.io/badge/Logic-C--Core%20Bindings-orange.svg)](#)
[![Framework](https://img.shields.io/badge/Framework-SSoT%20Architecture-blue.svg)](#)

This library centralizes system configuration logic and process management through direct integration with the **C-Core** (`libcore.so`).

> [!IMPORTANT]
> **TESTING BRANCH ONLY:** This feature is currently available exclusively in the `testing` branch for validation.

---

## 🏗️ Core Responsibilities

### 1. Data Integrity (Atomic Writes)
To prevent filesystem corruption during power failures or system crashes, the `write_atomic()` function implements a hardware-level safety protocol:

* **Procedure**: Data is first written to a temporary `.tmp` file.
* **Synchronization**: An `os.fsync()` (via C-Core) is executed to force data from software buffers to physical storage.
* **Commit**: The original file is replaced only after the sync is confirmed, using an atomic `replace()` operation.

### 2. Configuration Management
The system configuration (`/etc/default/steamos_diy.conf`) is managed as the **Single Source of Truth** (SSoT) with in-memory caching.

* **Efficient Access**: `get_ssot_var()` reads values via the C-Core on the first call and stores them in `_SSOT_CACHE`, eliminating redundant disk I/O.
* **Environment Injection**: At startup, SSoT variables are injected into `os.environ` to ensure they are available to all child processes and external scripts.

---

## 📊 Standardized Feedback & Logging

The library provides a unified interface for communication between framework components and the operating system.

| Function | Output Target | Purpose |
| :--- | :--- | :--- |
| **`notify()`** | `/dev/tty1` | Instant visual feedback on the boot console using ANSI escape codes. |
| **`jlog()`** | `systemd-journal` | Native API injection into the system journal with priority-based filtering. |
| **`sd_notify_ready()`** | `systemd` | Signals `READY=1` status to the system service manager. |

---

## 🛡️ Permissions & Process Management

The framework manages the transition between root privileges and user-space contexts to ensure data security.

* **Identity Detection** (`get_real_user`): Identifies the real user behind elevated sessions (via `sudo` or `pkexec`), essential for locating correct home paths and user configs.
* **Ownership Enforcement** (`fix_ownership`): Recursively adjusts file ownership to ensure the Steam user maintains proper access to configurations.
* **Native Execution** (`spawn_native`): Utilizes the C-Core for fork/exec operations in separate sessions, preventing "zombie" processes and reducing Python overhead.

---

### 📂 Framework Dependencies

| Component | Status | Core Engine Integration |
| :--- | :--- | :--- |
| **`session_launch.py`** | **Core Dependent** | Uses `write_atomic` and `monitor_pid` for zero-overhead lifecycle monitoring. |
| **`session_select.py`** | **Core Dependent** | Leverages `spawn_native` and `get_ssot_var` for synchronized session handovers. |
| **`sdy.py`** | **Core Dependent** | Utilizes `load_yaml_safe` and `apply_env_map` for zero-fork game execution. |
| **`backup_tool.py`** | **Core Dependent** | System state backup and validation tool. |
| **`restore.py`** | **Core Dependent** | Uses `check_root` and `fix_ownership` for safe, path-validated recovery. |
| **`Compatibility Shims`** | **Shim Layer** | Interceptors (`steamos_update`, etc.) using `jlog` for SteamOS emulation. |
| **`control_center.py`** | **UI Layer** | PyQt6 interface to manage system configs and hardware diagnostics. |

---
**[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)**.