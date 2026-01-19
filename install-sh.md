### 🏗️ Environment & Pre-Flight Checks

Before applying any changes, the installer performs a comprehensive system audit:

- **Arch Linux Verification** Confirms that the operating system is Arch-based.

- **Multilib Repository**: Checks if the `[multilib]` repository is enabled in `/etc/pacman.conf`. 

    If missing, it enables it to ensure compatibility with 32-bit Vulkan drivers (Steam).

- **Hardware Detection**: Detects AMD GPUs to ensure that vulkan-radeon drivers are prioritized and correctly configured.

###📦 Dependency Management

L'installer sincronizza i database di pacman e installa i componenti core necessari:

    Compositor: gamescope (il cuore del Game Mode).

    Performance: gamemode, mangohud, e lib32-mangohud.

    Graphics Stack: Driver Vulkan (vulkan-radeon) e ICD loader (32/64 bit).

    Steam Client: Assicura che l'ultima versione di Steam sia presente.

📂 3. System Directory Structure

Viene creata una gerarchia di cartelle dedicata per mantenere il sistema pulito:

    /usr/local/bin/: Binari principali del session switcher.

    /usr/local/bin/steamos-helpers/: "Sandbox" per gli script di compatibilità (Shims).

    /usr/bin/steamos-helpers/: Link simbolici per garantire che il Client Steam trovi gli helper nei percorsi attesi da Valve.

🔐 4. Privileged Access (Sudoers)

Per abilitare lo switch della sessione senza password (come su Steam Deck), viene creata una regola specifica in: 👉 /etc/sudoers.d/steamos-switcher

Accesso limitato esclusivamente a:

    set-sddm-session: Per aggiornare dinamicamente l'autologin di SDDM.

   steamos-session-select: Per gestire il ripristino della sessione Desktop.

🖥️ 5. SDDM & Wayland Integration

L'installer ottimizza il Display Manager per gestire i compositor Wayland:

    Genera /etc/sddm.conf.d/10-wayland.conf.

    Forza SDDM a utilizzare Wayland per prevenire conflitti di socket X11 (es. :0).

    Configura kwin_wayland con il flag --no-lockscreen per garantire transizioni istantanee.

🚀 6. Performance Optimization (setcap)

Questa è la fase più importante per la fluidità del gaming. L'installer applica le Linux Capabilities al binario di Gamescope:
Bash

sudo setcap 'cap_sys_admin,cap_sys_nice,cap_ipc_lock+ep' $(command -v gamescope)

    Perché?: Permette a Gamescope di abilitare il VRR (FreeSync), impostare priorità di calcolo (Nice) e bloccare la memoria (IPC Lock) senza richiedere i permessi di root, garantendo latenza minima.

🎭 7. Compatibility Shims Deployment

Infine, vengono distribuiti gli script "ponte" che emulano l'ambiente SteamOS:

    jupiter-biosupdate: Risponde "OK" ai check del firmware.

    steamos-update: Simula il successo degli aggiornamenti OTA.

    steamos-set-timezone: Intercetta le richieste di localizzazione della UI.

    🛡️ Safety & Reversibility

    Ogni file creato può essere rimosso istantaneamente utilizzando l'uninstaller incluso. Il progetto non sovrascrive mai i binari originali di sistema, operando esclusivamente in cartelle local o tramite file di configurazione separati in .d/ directories.