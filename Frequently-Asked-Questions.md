### **❓ Frequently Asked Questions (FAQ)**
Everything you need to know about using the SteamOS Switcher on your Linux system.

---

## **🎮 General Usage:**

**Q: How do I switch between Gaming Mode and Desktop Mode?**
- **From Desktop to Gaming Mode**: Click the "**Return to Gaming Mode**" icon on your KDE Plasma desktop or find it in your Applications Menu ("System" category).
- **From Gaming Mode to Desktop**: Press the `Steam` button, go to `Power`, and select "**Switch to Desktop**".

**Q: Is my game progress safe when I switch?**
- **A**: Yes. The script `os-session-select` is designed to signal Steam for a graceful shutdown. This triggers **Steam Cloud Sync**, ensuring your save games are uploaded before the session terminates.

**Q: Does this work with NVIDIA GPUs?**
- **A**: While the scripts are primarily optimized for **AMD (Mesa/Vulkan)**, they can work on NVIDIA with the `nvidia-open` drivers. However, Gamescope features like HDR and VRR may have limited support, and we focus our development on the Mesa stack (RADV/ANV).

---

## **🛠️ Technical Details**:

**Q: Why does the screen flicker or go black during the switch?**
- **A**: This is normal. The switcher stops the current Display Manager (SDDM) and starts a new Wayland compositor (Gamescope). We use `systemd-run` to ensure the transition is handled safely in the background.

**Q: Why do I see "SteamOS" update options in the settings?**
- **A**: The `steamos-helpers` scripts spoof a Valve-like environment. This "tricks" Steam into showing Gaming Mode UI features (TDP, refresh rate, etc.). The `steamos-update` shim will simply report "System up to date."

**Q: Can I change the resolution or refresh rate of the Gaming Mode?**
- **A**: Yes. Unlike previous versions, you no longer need to edit system scripts. You can simply edit your user configuration file at:
  `~/.config/steamos-diy/config`
  Adjust the `TARGET_WIDTH`, `TARGET_HEIGHT`, and `REFRESH_RATE` variables there.

**Q: When running a "System Update" in Gaming Mode, does my Linux install get updated?**
- **A**: No. The update button in the Steam UI is intercepted by a "shim" to prevent errors. You must continue to update your system using conventional methods (e.g., `pacman` or `pamac`). While you can set up automated updates on Arch, we recommend manual updates to maintain full control over your system's stability.

**Q: I have an NVIDIA GPU, can I install this?**
- **A**: **No.** SteamMachine-DIY is strictly engineered for the **Mesa Open Source stack** (RADV for AMD, ANV for Intel). NVIDIA's proprietary drivers do not currently support the full feature set required by Gamescope (like advanced HDR metadata and specific Wayland protocols) in the same way. While support might be considered in the future if driver compatibility improves, this project is currently for AMD/Intel builds only.

**Q: How can I revert the changes or uninstall the switcher?**
- **A**: The project is designed to be non-intrusive. To revert to a standard setup, simply run the `uninstall.sh` script provided in the repository. It will safely remove the symbolic links, the custom SDDM configuration, the Pacman Hook, and the sudoers rules, restoring your system to its original state without touching your personal data or Steam library.

---
⬅️ [Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)