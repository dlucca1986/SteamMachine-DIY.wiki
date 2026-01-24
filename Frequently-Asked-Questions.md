# ❓ Frequently Asked Questions (FAQ)

Everything you need to know about using the SteamMachine-DIY switcher on your Linux system.

---

## 🎮 General Usage

**Q: How do I switch between Gaming Mode and Desktop Mode?**
* **From Desktop to Gaming Mode**: Click the **"Return to Gaming Mode"** icon on your desktop or find it in the Applications Menu ("System" category).
* **From Gaming Mode to Desktop**: Press the `Steam` button, go to `Power`, and select **"Switch to Desktop"**.

**Q: Is my game progress safe when I switch?**
* **A**: Yes. The script `os-session-select` signals Steam for a graceful shutdown. This triggers **Steam Cloud Sync**, ensuring your save games are uploaded before the session terminates.

**Q: Can I change the resolution or refresh rate of the Gaming Mode?**
* **A**: Yes. You can customize your experience by editing your user configuration file at:
    `~/.config/steamos-diy/config`
    Adjust the `TARGET_WIDTH`, `TARGET_HEIGHT`, and `REFRESH_RATE` variables there.

---

## 🛠️ Technical Details

**Q: Why does the screen flicker during the switch?**
* **A**: This is expected. The switcher stops the current session and launches a new Wayland compositor (Gamescope). We use a detached `systemd-run` unit to ensure the transition is handled safely without graphical deadlocks.

**Q: Does this project support NVIDIA GPUs?**
* **A**: **No.** SteamMachine-DIY is strictly engineered for the **Mesa Open Source stack** (RADV for AMD, ANV for Intel). NVIDIA's proprietary drivers do not currently support the full feature set required by Gamescope (like advanced HDR metadata and specific Wayland protocols) in a standalone session.

**Q: Why do I see "SteamOS" update options in the settings?**
* **A**: The `steamos-helpers` scripts spoof a Valve-like environment to unlock Gaming Mode UI features (TDP, refresh rate, etc.). The "System Update" button in the UI is intercepted by a shim that simply reports "System up to date."

**Q: Does the "Update" button in Gaming Mode update my Arch Linux?**
* **A**: No. To maintain system stability, you must continue to update your system using conventional methods (e.g., `pacman -Syu`). The UI button is purely cosmetic to prevent errors.

---

## 🛡️ Maintenance & Safety

**Q: What happens if I set a resolution my monitor doesn't support?**
* **A**: Our **Safety Watchdog** will detect the crash within 3 seconds. It will then rename your faulty config to `config.broken` and launch a **Safe Mode** session using native hardware negotiation to ensure you are never locked out.

**Q: How can I uninstall the switcher?**
* **A**: The project is non-intrusive. Simply run the `uninstall.sh` script. It will remove all binaries, symlinks, SDDM configs, Pacman Hooks, and Sudoers rules, restoring your system to its original state.

---
[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)