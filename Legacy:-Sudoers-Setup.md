> [!CAUTION]
> ### 🏛️ LEGACY DOCUMENTATION
> This page refers to **Version 3.0.0 and below** (Manual scripts/SDDM).
> If you are using the new **(v3.1.0+) version**, please refer to the **[Agnostic: Architecture](Agnostic-Architecture)** page.
---

# 🛡️ Sudoers Configuration

This document covers the security policies and permission overrides configured by the installer to enable seamless, passwordless transitions between Desktop and Gaming Mode.

---

## 🛡️ Automated Security Setup

To achieve a "Console-like" experience, the system must be able to switch display sessions without a password prompt. This is critical because, inside the **Gamescope** environment, graphical password prompts (polkit) cannot be displayed. 

Without these specific bypass rules, the "Switch to Desktop" command would simply fail, resulting in a session hang or a black screen.

### The "Modular" Approach
The `install.sh` script automatically creates a dedicated security policy file at:
`/etc/sudoers.d/steamos-switcher`

This is the industry-standard way to handle permissions on Linux. It keeps your main system configuration (`/etc/sudoers`) untouched and ensures that all project-related rules are isolated and easy to manage.

---

## 🔍 What exactly was configured?

The installer grants passwordless execution **strictly** to the specific binaries required to manage session states. This allows the user to trigger a transition instantly.

The policy file authorizes:

* **`/usr/local/bin/set-sddm-session`**: Handles the SDDM autologin configuration overrides.
* **`/usr/local/bin/os-session-select`**: Orchestrates the graceful shutdown of Steam and cloud synchronization.

---

## 🛠️ Manual Verification

If you wish to verify the configuration or troubleshoot a "Permission Denied" error, you can inspect the policy file manually.

**Run the following command:**
```bash
sudo cat /etc/sudoers.d/steamos-switcher
```
**Expected Output:**

`ALL ALL=(ALL) NOPASSWD: /usr/local/bin/set-sddm-session`

`ALL ALL=(ALL) NOPASSWD: /usr/local/bin/os-session-select`


---

## 🛡️ Why is this safe?

* **Non-Invasive**: It doesn't modify core system files; it lives in a separate, modular directory.
* **Granular Security**: It only authorizes specific "wrappers". It does not grant your user general root access or a "blank check" for sudo.
* **Easy Removal**: When running the uninstaller, this file is deleted, immediately restoring the system's original security state.

---

⬅️ [Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)