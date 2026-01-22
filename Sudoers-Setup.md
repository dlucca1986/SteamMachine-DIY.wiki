## 🛡️ Sudoers Configuration

This document covers the security policies and permission overrides configured by the installer to enable seamless, passwordless transitions between Desktop and Gaming Mode.


---


## 🛡️ Automated Security Setup

To achieve a seamless transition between Gaming Mode and Desktop Mode, the system requires permission to switch display sessions without a password prompt.

Inside the Gamescope environment (Gaming Mode), password prompts cannot be displayed.

Without a specific bypass rule, the "Switch to Desktop" command would simply fail or result in a black screen.

The `install.sh` script handles this configuration automatically for you.

It creates a dedicated security policy files located at `/etc/sudoers.d/steamos-switcher`.

This is the professional way to handle permissions on Linux, as it leaves your main system configuration (`/etc/sudoers`) untouched.


---


## 🔍 What exactly was configured?
The installer grants passwordless execution **strictly** to these specific commands required to manage sessions and system state:

- `/usr/local/bin/set-sddm-session` : Handles the SDDM autologin configuration.

- `/usr/local/bin/steamos-session-select` : Manages the primary session return logic.

- `/usr/local/bin/os-session-select` : Orchestrates the graceful shutdown of Steam and cloud synchronization.

**Scope**: This allows the "Switch to Desktop" button to trigger the session change instantly.


---


## 🛠️ Manual Verification:
If you want to double-check the configuration or if the "Switch to Desktop" button isn't working as expected, you can verify the rule manually.

Run this command in your terminal:

```bash
sudo cat /etc/sudoers.d/steamos-switcher
```
The file will contain : 

```bash
ALL ALL=(ALL) NOPASSWD: /usr/local/bin/set-sddm-session
ALL ALL=(ALL) NOPASSWD: /usr/local/bin/os-session-select
ALL ALL=(ALL) NOPASSWD: /usr/local/bin/steamos-session-select
```


---


## 🛡️ Why is this safe?
Non-Invasive: It doesn't modify core system files. It lives in a dedicated directory.

Granular Security: It only authorizes specific "wrappers". It does not grant your user general root access or a blank check for `sudo`.

Easy Removal: When you run `uninstall.sh`, this file is automatically deleted, restoring your system's original security state.


---


## ❓ Troubleshooting:
If you receive a "Permission Denied" error during a session switch:

- **Verify File Permissions**:Sudo ignores policy files if they are too "open". The file must have **440**permissions. Check it with:

```bash
sudo ls -l /etc/sudoers.d/steamos-switcher
```

The output should show `-r--r-----`

- **Check Sudoers Syntax**: Ensure there are no typos if you edited the file manually. You can check the syntax with `sudo visudo -c`.


---
⬅️ [Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki) :