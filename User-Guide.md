# 📖 User Guide: How to use SteamOS Switcher

Congratulations! Now that you have installed the switcher, your PC is ready to behave like a Steam Deck. Here is everything you need to know to navigate between modes.

---

## 🎮 1. Entering Gaming Mode
To enjoy the full console experience, you just need to select the right session at login:
1. **Log out** of your current session.
2. On your login screen (SDDM), look for the **Session** menu (usually a small icon or dropdown).
3. Select **"SteamOS"** (or Gamescope).
4. Log in, and Steam will boot directly into the Handheld UI.

---

## 🖥️ 2. Switching to Desktop Mode
When you are in Gaming Mode and want to go back to KDE Plasma:
1. Press the **Steam Button** (or the mapped key on your controller/keyboard).
2. Go to **Power**.
3. Select **"Switch to Desktop"**.
4. The system will automatically close the gaming session and bring you back to your KDE Desktop without asking for a password (if you followed the [Sudoers Setup](Sudoers-Setup)).

---

## 🔙 3. Returning to Gaming Mode (One-Click)
Once you are on the Desktop, you don't need to log out manually to go back to your games:
* Look for the **"Return to Gaming Mode"** icon on your Desktop.
* Double-click it!
* The system will save your desktop state and jump straight back into the SteamOS UI.

> 💡 **Tip:** If the icon asks for permission the first time, click **"Execute"** or **"Trust and Launch"**.

---

## ⚙️ 4. Managing Updates
Your system is designed to handle the Steam "Update Error" gracefully. 
* If Steam asks to update, let it proceed. 
* Our scripts simulate the correct system signals so that Steam believes the update was successful, keeping the UI clean and functional.

---

### 🆘 Need Help?
If the switch doesn't happen automatically or asks for a password, please check the [Sudoers Setup](Sudoers-Setup) page to ensure permissions are configured correctly.

---
[⬅️ Back to Home](../../)