# 🛠️ Agnostic Troubleshooting (v3.1.0+)

> [!TIP]
> This page is for the **Systemd-native version**.
>
> In Version 3.1.0+, the system is designed to be self-healing. When an error occurs, the most important tool is the **Global Log**.

---

La pagina è quasi perfetta, ma c'è una piccola ripetizione nel titolo della sezione 1 (appare due volte). Ho pulito la struttura, rimosso il duplicato e rifinito il testo per renderlo fluido.

Ecco la versione definitiva e pulita in formato RAW:

Markdown
# 🛠️ Agnostic Troubleshooting (v3.1.0+)

> [!TIP]
> This page is for the **Systemd-native version**. In Version 3.1.0+, the system is designed to be self-healing. When an error occurs, the most important tool is the **Global Log**.

---

## 🔍 1. Understanding the Global Log

Every component of SteamMachine-DIY (the Launcher, the `sdy` wrapper, and the Systemd units) now writes to a centralized log file. Logs are tagged so you can instantly identify where the boot or launch sequence failed.

**To view the log:** `cat /var/log/steamos-diy.log`

| Tag | Phase | Purpose |
| :--- | :--- | :--- |
| `[INIT]` | **Identity** | Detects UID, User, and environment variables. |
| `[CONFIG]` | **Hardware** | Shows hardware mapping, DRM detection, and resolution choices. |
| `[LAUNCH]` | **Execution** | The final Gamescope command line being sent to the GPU. |
| `[CRITICAL]` | **Recovery** | Watchdog triggers and Safe Mode recovery attempts. |
| `[STEAM_ERR]` | **Internal** | Automatic extraction of Steam's internal errors using the **SDY Marker**. |

---

## 💡 2. Pro Tip: Diagnostic Aliases

To make debugging easier, we recommend adding these aliases to your `.bashrc` or `.zshrc`. They allow you to monitor your system in real-time or pull specific error reports instantly.

> [!NOTE]
> ### ⌨️ Recommended Aliases
> ```bash
> # Monitor the system live (Real-time logs)
> alias sdy-logs='tail -f /var/log/steamos-diy.log'
> 
> # Extract only critical errors and watchdog events
> alias sdy-errors='grep -E "\[CRITICAL\]|\[STEAM_ERR\]" /var/log/steamos-diy.log'
> 
> # Check the current status of the Systemd Orchestrator
> alias sdy-status='systemctl --user status steamos-gamemode.service'
> ```

---

## 🚀 3. Common Issues & Solutions

### A. Black Screen at Boot (The KMS Issue)
If TTY1 stays black but the system is "running", the GPU driver loaded too late.
* **The Fix**: Enable **Early KMS**. This ensures `amdgpu` or `i915` is loaded by the kernel before the services start.
* **Reference**: Check the **[Zero-DM Setup](Zero-DM-Setup)** for instructions.

### B. "Switch to Desktop" Missing or Non-Responsive
If the Power Menu doesn't trigger the switch:
* **Manual Trigger**: Switch to TTY2 (`Ctrl+Alt+F2`) and run:
  `steamos-session-select plasma`
* **Check Polkit**: Ensure the helpers are correctly symlinked in `/usr/bin/steamos-polkit-helpers/`.

### C. Safe Mode Triggered
If the system boots into a low resolution (720p) and everything feels slow:
* **Reason**: The **10-Second Watchdog** detected a crash and forced Safe Mode.
* **Action**: Run `sdy-errors` to see why the main launch failed (usually an unsupported resolution or a missing Vulkan driver).

---

## 🛡️ 4. Advanced Debugging Tools

If the logs are not enough, use these commands to check the hardware state:

| Command | Purpose |
| :--- | :--- |
| `sudo fuser -v /dev/dri/card*` | See which process is currently locking the GPU. |
| `gamescope --version` | Verify that the compositor is correctly installed. |
| `journalctl --user -u steamos-gamemode.service` | View deep-level Systemd unit logs. |

---
[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)