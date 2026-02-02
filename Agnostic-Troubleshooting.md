# 🛠️ Agnostic Troubleshooting (v3.1.0+)

> [!TIP]
> This page is for the **Systemd-native version**. If you are using the old version with SDDM, please refer to the [Legacy Troubleshooting](Legacy-Troubleshooting) page.

In Version 3.1.0+, the system is designed to be self-healing. When an error occurs, the most important tool is the **Global Log**.

---

## 🔍 1. The Power of Logs

Every component of SteamMachine-DIY (the Launcher, the `sdy` wrapper, and the Systemd units) now writes to a centralized log file.

### View the Global Log
Run this command in a terminal (or from TTY2 if the UI is frozen):
```bash
cat /var/log/steamos-diy.log
```