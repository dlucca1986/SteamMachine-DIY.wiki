# 🛡️ Sudoers Configuration (v3.1.0+)

> This document covers the security policies and permission overrides configured to enable seamless, passwordless transitions between Desktop and Gaming Mode using the new **systemd-based** architecture.

---

## 🛡️ Why Passwordless Sudo?

To achieve a "Console-like" experience, the system must be able to switch display sessions and launch the compositor without a password prompt. This is critical because:

1.  **Seamless Transitions**: Manual password entry breaks the immersion and flow between modes.
2.  **Graphical Limitations**: Inside the **Gamescope** environment, standard graphical password prompts (Polkit) often cannot be displayed or interact with the user, leading to session hangs.

Without these specific rules, the "Switch Mode" commands would fail silently or result in a black screen.

---

## 🛡️ Automated Security Setup

The `install.sh` script automatically creates a dedicated, isolated security policy file at:  
`/etc/sudoers.d/steamos-diy`

This follows the Linux industry standard: it keeps your main `/etc/sudoers` file untouched, ensuring that project-related rules are modular, easy to audit, and safe to remove.

### 🔍 Security Policy Breakdown

The policy grants passwordless execution **strictly** to the components required for session management and hardware interaction.

| Permission | Purpose |
| :--- | :--- |
| `systemctl start/stop steamos-gamemode@*` | Allows switching to Game Mode for any logged-in user. |
| `systemctl start/stop steamos-desktop@*` | Allows returning to Desktop Mode (KDE Plasma). |
| `/usr/local/bin/steamos-session-launch` | Authorizes the core script that initializes the Steam/Gamescope session. |

---

## 🛠️ Manual Verification

To verify that the permissions have been applied correctly or to troubleshoot "Permission Denied" errors, you can inspect the policy file:

**Run the following command:**
```bash
sudo cat /etc/sudoers.d/steamos-diy
```

**Expected Agnostic Output**:

```bash
# --- SteamOS-DIY: Passwordless Sudo Privileges ---

# Session Launchers
%wheel ALL=(ALL) NOPASSWD: /usr/local/bin/steamos-session-launch

# Service Management (User-Agnostic)
# The wildcard '*' allows any user in the 'wheel' group to manage their own sessions
%wheel ALL=(ALL) NOPASSWD: /usr/bin/systemctl start steamos-gamemode@*
%wheel ALL=(ALL) NOPASSWD: /usr/bin/systemctl stop steamos-gamemode@*
%wheel ALL=(ALL) NOPASSWD: /usr/bin/systemctl start steamos-desktop@*
%wheel ALL=(ALL) NOPASSWD: /usr/bin/systemctl stop steamos-desktop@*
```

---

## 🛡️ Security Best Practices

* **User-Agnostic (`%wheel`)**: Instead of hardcoding a specific username, we use the `%wheel` group. This ensures the tool works for any authorized administrator on the system.
* **Granular Control**: We use wildcards (`@*`) to limit sudo access specifically to SteamOS-DIY services, preventing unauthorized access to other system units.
* **Safe Uninstallation**: The uninstaller completely removes this file, instantly restoring your system's original security posture.

---

⬅️ [Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)