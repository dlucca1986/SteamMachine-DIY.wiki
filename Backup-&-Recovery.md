[![Version](https://img.shields.io/badge/Version-1.0.0-blue.svg)](https://github.com/dlucca1986/SteamMachine-DIY)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Logic](https://img.shields.io/badge/Logic-Surgical%20State%20Capture-blue.svg)](#)
[![Integrity](https://img.shields.io/badge/Integrity-Atomic%20Restoration-orange.svg)](#)


This page provides a technical overview of the **SteamMachine-DIY Backup & Recovery Tool**. This utility ensures system resilience by performing surgical snapshots of the SSoT configurations, user-defined game profiles, and dynamic symbolic links, allowing for a full environment reconstruction on any compatible hardware.

---

## 🛠️ Integrated Tools

The restoration suite consists of three main components working in harmony:
1. **`backup.py`**: The engine that collects SSoT configs, systemd services, and user profiles.
2. **`restore.py`**: The restoration engine that reconstructs the environment and fixes ownership permissions.
3. **Control Center**: The graphical interface to manage these tasks easily.

---

## 🖥️ Using the Control Center
The easiest way to manage your data is through the **Maintenance** tab in the Control Center.

### Creating a Backup
1. Navigate to the **Maintenance** tab.
2. Click on **📦 Create Full System Backup**.
3. A `pkexec` prompt will ask for your password to access system files.
4. The system will create a compressed `.tar.gz` archive in your home directory named `steamos_diy_backup_YYYYMMDD.tar.gz`.

### Restoring the System
1. Click on **🔄 Restore from Archive**.
2. Select the `.tar.gz` file you previously created.
3. The tool will automatically:
   - Restore system configurations (`/etc/default/steamos_diy.conf`).
   - Restore all game profiles in `games.d/`.
   - Reconstruct symbolic links.
   - **Fix Permissions**: Automatically re-assigns ownership to your user even if the restore was run as root.

---

## 🔍 Surgical Logic (How it works)

Unlike a full disk clone, SteamMachine-DIY uses a **Surgical Mapping** strategy. It only backs up what matters:

| Source Path | Description |
|:---|:---|
| `/etc/default/steamos_diy.conf` | The Single Source of Truth (SSoT) |
| `/usr/local/lib/steamos_diy/` | The core Python scripts |
| `~/.config/steamos_diy/` | Global YAML and `games.d/` profiles |
| `/etc/systemd/system/steamos_diy.service` | The boot supervisor service |

### Dynamic Symlink Reconstruction
During backup, the system generates a temporary script called `restore_links.sh`. 
- **The Problem**: Hardcoded symlinks often break when moving between different Linux versions.
- **Our Solution**: We save the *intent* of the link. During restoration, the script dynamically recreates the links on the fly, ensuring your Gamescope and Steam mappings are always valid.

---

## ⌨️ Command Line Usage (Advanced)
If the UI is unavailable, you can run the tools manually from the terminal:

**To Backup:**
```bash
sudo python3 /usr/local/lib/steamos_diy/backup.py
```

**To Restore:**
```bash
sudo python3 /usr/local/lib/steamos_diy/restore.py /path/to/your/backup.tar.gz
```

---

## ⚠️ Important Notes
* **Atomic Safety**: The restoration process reloads the `systemd` daemon automatically to ensure the session launcher is ready immediately.
* **Ownership**: The restore tool is aware of your `SUDO_USER` and will ensure that files in your home directory are not locked as "root" after extraction.

---
**[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)**.