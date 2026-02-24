# 🛰️ Boot Sequence & Systemd Architecture

[![Version](https://img.shields.io/badge/Version-1.0.0-green.svg)](https://github.com/dlucca1986/SteamMachine-DIY)
[![Logic](https://img.shields.io/badge/Logic-Systemd%20Service%20Architecture-blue.svg)](#)

This page explains how SteamMachine-DIY achieves a **Display Manager-less boot**. By replacing traditional login managers (GDM/SDDM) with a dedicated systemd service, we ensure a "direct-to-GPU" experience with zero overhead and professional session handling.

---

## 🏗️ 1. The Graphical Target Integration
Traditional desktops rely on a Display Manager (DM) to reach the `graphical.target`. We bypass this by hijacking the boot flow:

* **Target Locking**: The installer sets the system default to `graphical.target`.
* **Service Hijacking**: We disable standard DMs (SDDM, GDM, LightDM, LXDM) to prevent them from seizing TTY7 or TTY1.
* **Hard Lock**: The `steamos_diy.service` is linked directly into `/etc/systemd/system/graphical.target.wants/`, ensuring it is the primary provider for the graphical session.

---

## 🚀 2. The Core Service (`steamos_diy.service`)
Instead of a fragile autologin script, we use a formal systemd unit for professional session supervision:

* **PAM Integration**: Using `PAMName=login` initializes a real, authenticated user session. This grants the system permission to access sound (Pipewire), hardware acceleration, and mount points without secondary login prompts.
* **TTY Exclusive Control**: The service takes control of `/dev/tty1`, suppressing blinking cursors or kernel logs during the transition to Gamescope.
* **Automatic Recovery**: If a session crashes, systemd's `Restart=always` policy attempts to restore the UI within 2 seconds.

---

## 🏎️ 3. Performance Optimization: Killing Plymouth
For a true "Zero Overhead" boot, we recommend **removing Plymouth**. While it provides a splash screen, it adds a redundant middleware layer that adds latency and potential flickering between the kernel and the Gamescope compositor.

### **Step 1: Cleanup Initramfs Logic**
Depending on your distribution and toolchain, perform one of the following:

#### **A. For Systems using `mkinitcpio` (Standard Arch)**
1. **Edit hooks:** `sudo nano /etc/mkinitcpio.conf` and remove `plymouth` from the `HOOKS` array.
2. **Rebuild:** `sudo mkinitcpio -P`

#### **B. For Systems using `dracut` (EndeavourOS / Modern Defaults)**
1. **Remove package