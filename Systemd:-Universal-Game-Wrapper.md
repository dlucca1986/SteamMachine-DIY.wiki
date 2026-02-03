# 🎮 Universal Game Wrapper (`sdy`)

> The `sdy` script is the "engine room" of the SteamMachine-DIY project.
>
> It is an intelligent wrapper designed to sit between Steam and your games, handling environment injection, per-game configurations, and advanced diagnostics without ever touching Steam's internal files.

---

## 🚀 1. What exactly does it do?

When you launch a game through `sdy`, the script performs three critical tasks:

1.  **Dynamic Profiling**: It identifies the game via its installation folder and loads the specific configuration file from `~/.config/steamos-diy/games/`.
2.  **Command Injection**: It builds the final command line by adding "wagons" to the execution train (Prefixes and Arguments).
3.  **Diagnostic Sync**: It places a "Marker" in Steam's internal logs, allowing the system to extract specific game errors into the Global Log (`/var/log/steamos-diy.log`).

---

## 🛠️ 2. How to use it (Activation)

To enable the wrapper for any game in Steam:

1.  Right-click the game in your **Library** -> **Properties**.
2.  In the **Launch Options** field, enter:
    ```bash
    sdy %command%
    ```
*That's it! From now on, `sdy` manages the entire lifecycle of that game.*

---

## ⚙️ 3. Configuration Hierarchy & Logic

The system uses a **cascading load order**. This means sdy first reads your global rules and then applies specific game rules on top of them.

| File | Role | If a conflict occurs... | 
| :--- | :--- | :--- |
| `global.conf` | **The Foundation** | Provides the default "gear" for every game. |
| `<Your_Game>.conf` | **The Override** | Wins the conflict. Specific settings always have the last word. |

### 🚂 The Execution Train Anatomy
The final command is assembled following this exact spatial order:

* `[Global Pre] + [Game Pre]` + **🚂 GAME.exe** + `[Global Args] + [Game Args]`

#### A. EXTRA TOOLS (`GAME_PRE_COMMAND`) - *The Equipment* 🎒
These tools are **CUMULATIVE** (they add up).
* **Logic**: If `global.conf` has `mangohud` and your game file has `gamemoderun`, the train will have **both**.
* **Analogy**: It’s like putting on a shirt (Global) and then a jacket (Game). You end up wearing both layers.

#### B. GAME OPTIONS (`GAME_ARGS`) - *The Instructions* 📝
These options follow the **"Last Order"** rule.
* **Logic**: If `global.conf` says `-vulkan` but `Your_Game.conf` says `-opengl`, the game engine reads both but executes only the last one it hears (`-opengl`).
* **Analogy**: If your **Mom** tells you "Turn left" (**Global**) but then screams "Turn right!" (**Game**) at the last second, you turn right.

> [!IMPORTANT] 
> **Why this matters**:
> This hierarchy allows you to set a "lazy" global configuration (like forcing Vulkan everywhere) and only fix the 1% of games that crash with it by simply adding -opengl in their specific .conf file.
> You never have to touch the global file to fix a single game.


> [!TIP]
> **Auto-Generation**: You don't need to create files manually! The first time you launch a game with `sdy %command%`, the script will automatically generate a template ready for editing.


---

## 🔍 4. Diagnostic Integration
The `sdy` wrapper is the source of the `[STEAM_ERR]` tags in your global log.

1.  **SDY Marker**: The script writes `--- SDY_REATTIVO_START: [GameName] ---` into Steam's `console-linux.txt`.
2.  **Watchdog**: If the game crashes, the system looks for that marker and mirrors everything that happened after it into the global log `/var/log/steamos-diy.log`.
3.  **Real-time Debugging**: You can monitor logs instantly using the `sdy-log` alias in your terminal.

---

## 📝 Practical Configuration Example

This is how an auto-generated file looks after customization:
**Path:** `~/.config/steamos-diy/games/Your_Game.conf`

```bash
# Custom settings for Your_Game

# 1. Equip the FPS monitor and optimize CPU (The Equipment)
export GAME_PRE_COMMAND="mangohud gamemoderun"

# 2. Tell the engine to skip the intro logos (The Instructions)
export GAME_ARGS="-novid"
```

---

## ⚠️ Golden Rules to Avoid Errors

> [!CAUTION]
> 1. **No Spaces**: Never write `VAR = VALUE`. Always use `VAR=VALUE`.
> 2. **Use Quotes**: Always wrap your commands in double quotes `"..."` to prevent spaces from breaking the script.
> 3. **Export**: Always include the `export` keyword before the variable, or the game won't see it!

---

## 🛠️ 5. How to Edit: Files or GUI?

`SteamMachine-DIY` offers full flexibility. Whether you are a "terminal warrior" or a "controller player," you can manage your settings using two perfectly synchronized methods:

### A. The Expert Way (Manual Editing)
Best for power users who want precise control via terminal or text editor.
* **System Settings**: `/etc/default/steamos-diy` (Master display & safety).
* **Global Game Tweaks**: `~/.config/steamos-diy/games/global.conf`.
* **Per-Game Profiles**: `~/.config/steamos-diy/games/<Your_Game>.conf`.

### B. The Easy Way (Control Center GUI)
Best for a seamless, console-like experience directly from the UI.
* **Visual Toggles**: Enable **MangoHud**, **HDR**, or **VRR** with a single click.
* **Game Profiler**: Manage your `%command%` injections without typing code.
* **Real-time Sync**: The GUI reads and writes to the exact same `.conf` files mentioned above.

> [!NOTE]
> **Dynamic Integration**: The system stays in sync. You can tweak a file manually and see the change reflected in the Control Center instantly, and vice versa.

👉 **[Read the Control Center Guide here](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Systemd:-SteamMachine%E2%80%90DIY-Control-Center)**

---

[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)