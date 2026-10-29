<div align="center">
  <img src="https://raw.githubusercontent.com/Kestrel-Arch/Kestrel-Installer/main/airootfs/gui-src/ui/logo.png" alt="Kestrel Arch Logo" width="110" />

  <h1>Kestrel Arch Official Installation &amp; Recovery Manual</h1>
  
  <p><strong>Step-by-Step Provisioning, Partitioning, Workspace Configuration, and In-Place Rescue</strong></p>

  <p>
    <a href="https://github.com/Kestrel-Arch/Kestrel-Installer/releases"><img src="https://img.shields.io/badge/ISO_Releases-Hugging_Face_CDN-06B6D4?style=for-the-badge&logo=huggingface&logoColor=white" alt="Releases" /></a>
    <a href="https://slint.dev/"><img src="https://img.shields.io/badge/Interface-Slint_Wayland_Kiosk-14B8A6?style=for-the-badge&logo=wayland&logoColor=white" alt="Slint UI" /></a>
    <a href="https://www.rust-lang.org/"><img src="https://img.shields.io/badge/Backend-Pure_Rust_Engine-dea584?style=for-the-badge&logo=rust&logoColor=white" alt="Rust Engine" /></a>
  </p>

  <p>
    <a href="#1-pre-installation--bootable-media-preparation"><img src="https://api.iconify.design/lucide/usb.svg?color=%2306b6d4" width="16" height="16" align="absmiddle" /> <strong>1. Media Preparation</strong></a> &nbsp;&bull;&nbsp;
    <a href="#2-visual-ui-architecture--interactive-preview"><img src="https://api.iconify.design/lucide/monitor.svg?color=%2306b6d4" width="16" height="16" align="absmiddle" /> <strong>2. Slint UI Blueprints</strong></a> &nbsp;&bull;&nbsp;
    <a href="#3-step-by-step-graphical-installation-walkthrough"><img src="https://api.iconify.design/lucide/Compass.svg?color=%2306b6d4" width="16" height="16" align="absmiddle" /> <strong>3. GUI Walkthrough</strong></a> &nbsp;&bull;&nbsp;
    <a href="#4-in-place-system-recovery-step-70--cli"><img src="https://api.iconify.design/lucide/life-buoy.svg?color=%2306b6d4" width="16" height="16" align="absmiddle" /> <strong>4. System Recovery</strong></a> &nbsp;&bull;&nbsp;
    <a href="#5-troubleshooting--usb-log-diagnostics"><img src="https://api.iconify.design/lucide/file-Search.svg?color=%2306b6d4" width="16" height="16" align="absmiddle" /> <strong>5. Diagnostics</strong></a>
  </p>
</div>

---

## <img src="https://api.iconify.design/lucide/usb.svg?color=%2306b6d4" width="24" height="24" align="absmiddle" /> 1. Pre-Installation & Bootable Media Preparation

### <img src="https://api.iconify.design/lucide/layers.svg?color=%2314b8a6" width="20" height="20" align="absmiddle" /> Choosing Your ISO Edition
Kestrel Arch distributes two purpose-built ISO images via our global Hugging Face Dataset CDN:

| Edition | Image Name | Size | Internet Required | Included Workspaces & Browsers | Best For |
| :--- | :--- | :--- | :---: | :--- | :--- |
| **Offline Edition** | `Kestrel-Arch(offline).iso` | ~4.3 GB | **No** (100% Air-Gapped) | **Hyprland**, **KDE Plasma 6**, **XFCE 4.18+** + **Falkon** + **SDDM** | Air-gapped machines, unstable Wi-Fi, or sub-3-minute local deployments |
| **Online Edition** | `Kestrel-Arch(online).iso` | ~1.7 GB | **Yes** (Ethernet / Wi-Fi) | All **17 Workspaces**, **5 Greeters (+ Variants)**, & **5 Browsers** | Bleeding-edge package versions and full customization |

### <img src="https://api.iconify.design/lucide/hard-drive-download.svg?color=%2314b8a6" width="20" height="20" align="absmiddle" /> Flashing the ISO to a USB Drive

#### Linux / macOS (`dd`)
Identify your USB device using `lsblk` (e.g., `/dev/sdb` or `/dev/nvme1n1`—do **not** specify a partition number like `/dev/sdb1`) and write the image directly:
```bash
sudo dd if=Kestrel-Arch\(offline\).iso of=/dev/sdX bs=4M status=progress oflag=sync
```

#### Windows / Cross-Platform GUI Tools
* **[Ventoy](https://www.ventoy.net/) (Recommended):** Format your USB once with Ventoy and copy `Kestrel-Arch(offline).iso` or `Kestrel-Arch(online).iso` directly onto the drive. Boot in either **Normal Mode** or **GRUB2 Mode**.
* **[Rufus](https://rufus.ie/):** Select your USB device, pick the Kestrel ISO, and when prompted, select **Write in DD Image mode**.
* **[BalenaEtcher](https://etcher.balena.io/):** Select the ISO, select your target USB flash drive, and click **Flash**.

### <img src="https://api.iconify.design/lucide/cpu.svg?color=%2314b8a6" width="20" height="20" align="absmiddle" /> BIOS / UEFI Firmware Checklist
1. **Disable Secure Boot:** Enter your motherboard BIOS/UEFI setup (`F2`, `F12`, `Del`, or `Novo` button on Lenovo laptops) and ensure **Secure Boot** is set to **Disabled**.
2. **SATA Controller Mode:** Set your storage controller to **AHCI** (not Intel RST / RAID) so Linux can detect NVMe and SATA drives natively.
3. **Boot Mode Consistency:**
   * **Modern Machines (UEFI):** Boot the USB entry prefixed with `UEFI: <USB Name>`. Kestrel will automatically unlock `GRUB`, `Limine`, `systemd-boot`, and `rEFInd`.
   * **Legacy BIOS Machines (e.g., Lenovo G560e):** Boot the standard BIOS USB entry. Kestrel will automatically detect the absence of `/sys/firmware/efi`, restrict bootloader choices to universal BIOS-compatible loaders (`GRUB` and `Limine`), and enforce the active MBR `boot` flag.

---

## <img src="https://api.iconify.design/lucide/monitor.svg?color=%2306b6d4" width="24" height="24" align="absmiddle" /> 2. Visual UI Architecture & Interactive Preview

Below are vector SVG renders of the actual **Slint 1.7.2 (`installer.slint`)** Wayland interface that launches automatically inside `cage` when you boot the Kestrel Arch ISO.

### <img src="https://api.iconify.design/lucide/layout.svg?color=%2314b8a6" width="20" height="20" align="absmiddle" /> Screen A: Landing Screen (`active_step == 0`) & Partition Manager (`active_step == 30`)

<div align="center">
  <img src="docs/assets/ui-preview-step0-step30.svg" alt="Kestrel Arch Slint UI Preview" width="100%" />
</div>

<details open>
<summary><strong> Inline Vector Render: Kestrel Arch Slint UI (Step 30 — Partitioning Strategy &amp; Visualizer)</strong></summary>
<br />
<div align="center">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 920 620" width="100%" style="max-width: 880px; background: #020617; border-radius: 16px; font-family: 'Segoe UI', Roboto, sans-serif;">
  <defs>
    <linearGradient id="cyanGrad" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#14B8A6" />
      <stop offset="100%" stop-color="#06B6D4" />
    </linearGradient>
    <filter id="cyanGlow" x="-10%" y="-10%" width="120%" height="120%">
      <feDropShadow dx="0" dy="0" stdDeviation="12" flood-color="#06B6D4" flood-opacity="0.22" />
    </filter>
  </defs>

  <!-- Outer Window Background -->
  <rect width="920" height="620" fill="#020617" rx="16" />

  <!-- Main Card Container (880x640 scaled) -->
  <rect x="30" y="20" width="860" height="580" rx="20" fill="#040D14" stroke="#06B6D4" stroke-width="1.5" filter="url(#cyanGlow)" />

  <!-- Top Header Bar -->
  <g transform="translate(65, 50)">
    <!-- Kestrel Emblem Polygon -->
    <polygon points="16,2 30,28 16,22 2,28" fill="url(#cyanGrad)" />
    <text x="45" y="21" fill="#E5E7EB" font-size="14" font-weight="700" letter-spacing="2.5">KESTREL ARCH</text>
    <rect x="640" y="2" width="145" height="24" rx="12" fill="#06B6D418" stroke="#06B6D4" stroke-width="1" />
    <text x="712" y="18" fill="#A5F3FC" font-size="11" font-weight="600" text-anchor="middle">UEFI • x86-64-v3</text>
  </g>

  <!-- Step Title & Subtitle -->
  <text x="460" y="115" fill="#A5F3FC" font-size="22" font-weight="700" text-anchor="middle">Partitioning Strategy</text>
  <text x="460" y="138" fill="#9CA3AF" font-size="12" text-anchor="middle">Select how you would like to structure partitions on /dev/nvme0n1 - 512.0G</text>

  <!-- Partition Visualizer Bar -->
  <g transform="translate(95, 155)">
    <text x="0" y="12" fill="#D1D5DB" font-size="11" font-weight="600">Partition layout context for /dev/nvme0n1</text>
    <rect x="0" y="20" width="730" height="22" rx="4" fill="#1F2937" />
    <!-- EFI Partition Segment -->
    <rect x="0" y="20" width="65" height="22" rx="4" fill="#EF4444" />
    <!-- Root Partition Segment -->
    <rect x="65" y="20" width="465" height="22" fill="#F59E0B" />
    <!-- Home / Data Partition Segment -->
    <rect x="530" y="20" width="200" height="22" rx="4" fill="#10B981" />

    <!-- Legend -->
    <g transform="translate(0, 52)">
      <rect x="0" y="2" width="8" height="8" rx="2" fill="#EF4444" />
      <text x="14" y="10" fill="#9CA3AF" font-size="10">/dev/nvme0n1p1 • vfat (512.0M)</text>

      <rect x="195" y="2" width="8" height="8" rx="2" fill="#F59E0B" />
      <text x="209" y="10" fill="#9CA3AF" font-size="10">/dev/nvme0n1p2 • btrfs (350.0G)</text>

      <rect x="400" y="2" width="8" height="8" rx="2" fill="#10B981" />
      <text x="414" y="10" fill="#9CA3AF" font-size="10">/dev/nvme0n1p3 • ext4 (161.5G)</text>
    </g>
  </g>

  <!-- Radio Option 1: Wipe Disk (Active) -->
  <g transform="translate(95, 232)">
    <rect width="730" height="68" rx="8" fill="#06B6D412" stroke="#06B6D4" stroke-width="1.5" />
    <circle cx="30" cy="34" r="10" fill="none" stroke="#06B6D4" stroke-width="2" />
    <circle cx="30" cy="34" r="5" fill="#06B6D4" />
    <text x="55" y="29" fill="#A5F3FC" font-size="14" font-weight="700">Wipe Disk</text>
    <text x="55" y="48" fill="#9CA3AF" font-size="12">Erase the entire drive and automatically build fresh partitions (ext4 or Btrfs).</text>
  </g>

  <!-- Radio Option 2: Replace Partition -->
  <g transform="translate(95, 312)">
    <rect width="730" height="68" rx="8" fill="transparent" stroke="#1F2937" stroke-width="1.5" />
    <circle cx="30" cy="34" r="10" fill="none" stroke="#6B7280" stroke-width="2" />
    <text x="55" y="29" fill="#E5E7EB" font-size="14" font-weight="700">Replace Partition</text>
    <text x="55" y="48" fill="#6B7280" font-size="12">Format a specific target partition without touching the rest of the drive.</text>
  </g>

  <!-- Radio Option 3: Advanced Partition Manager -->
  <g transform="translate(95, 392)">
    <rect width="730" height="68" rx="8" fill="transparent" stroke="#1F2937" stroke-width="1.5" />
    <circle cx="30" cy="34" r="10" fill="none" stroke="#6B7280" stroke-width="2" />
    <text x="55" y="29" fill="#E5E7EB" font-size="14" font-weight="700">Advanced Partition Manager</text>
    <text x="55" y="48" fill="#6B7280" font-size="12">Launch GParted to format partitions (Btrfs/ext4/XFS are preserved automatically).</text>
  </g>

  <!-- Bottom Navigation Buttons -->
  <g transform="translate(245, 500)">
    <!-- Back Button -->
    <rect x="0" y="0" width="200" height="45" rx="6" fill="transparent" stroke="#374151" stroke-width="1.5" />
    <text x="100" y="28" fill="#E5E7EB" font-size="14" font-weight="600" text-anchor="middle">Back</text>

    <!-- Next Step Button -->
    <rect x="220" y="0" width="200" height="45" rx="6" fill="url(#cyanGrad)" />
    <text x="320" y="28" fill="#000000" font-size="14" font-weight="700" text-anchor="middle">Next Step</text>
  </g>
</svg>
</div>
</details>

### <img src="https://api.iconify.design/lucide/terminal-square.svg?color=%2314b8a6" width="20" height="20" align="absmiddle" /> Screen B: Live Telemetry & Scrollable Log Console (`active_step == 6`)

<details open>
<summary><strong> Inline Vector Render: Kestrel Arch Slint UI (Step 6 — Deployment Telemetry &amp; USB Log Exporter)</strong></summary>
<br />
<div align="center">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 920 560" width="100%" style="max-width: 880px; background: #020617; border-radius: 16px; font-family: 'Segoe UI', Roboto, sans-serif;">
  <defs>
    <linearGradient id="cyanGrad2" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#14B8A6" />
      <stop offset="100%" stop-color="#06B6D4" />
    </linearGradient>
  </defs>

  <rect width="920" height="560" fill="#020617" rx="16" />
  <rect x="30" y="20" width="860" height="520" rx="20" fill="#040D14" stroke="#06B6D4" stroke-width="1.5" />

  <!-- Header -->
  <g transform="translate(65, 45)">
    <polygon points="16,2 30,28 16,22 2,28" fill="url(#cyanGrad2)" />
    <text x="45" y="21" fill="#E5E7EB" font-size="14" font-weight="700" letter-spacing="2.5">KESTREL ARCH</text>
  </g>

  <!-- Title -->
  <text x="460" y="110" fill="#A5F3FC" font-size="20" font-weight="800" letter-spacing="2" text-anchor="middle">DEPLOYING INFRASTRUCTURE</text>

  <!-- Progress Bar Track -->
  <rect x="95" y="130" width="730" height="20" rx="6" fill="#0F172A" stroke="#1E293B" stroke-width="1" />
  <!-- Progress Bar Fill (68%) -->
  <rect x="95" y="130" width="496" height="20" rx="6" fill="url(#cyanGrad2)" />

  <!-- Real-Time Regex Status Text -->
  <text x="460" y="175" fill="#9CA3AF" font-size="13" text-anchor="middle">(94/138) installing linux-cachyos (6.12.4-1)...</text>

  <!-- Toggle Console Button -->
  <text x="460" y="202" fill="#06B6D4" font-size="12" font-weight="600" text-anchor="middle">▼ Hide Deployment Logs</text>

  <!-- Scrollable TextEdit Log Box -->
  <g transform="translate(95, 215)">
    <rect width="730" height="225" rx="8" fill="#000000" stroke="#1F2937" stroke-width="1.5" />
    <!-- Scrollbar Track & Thumb -->
    <rect x="718" y="6" width="6" height="213" rx="3" fill="#111827" />
    <rect x="718" y="95" width="6" height="70" rx="3" fill="#06B6D4" />

    <!-- Terminal Lines -->
    <g font-family="'Cascadia Code', Consolas, monospace" font-size="11.5" fill="#E5E7EB">
      <text x="14" y="24" fill="#10B981">&gt; Kestrel Pure-Rust Provisioning Engine engaged.</text>
      <text x="14" y="42" fill="#A5F3FC">&gt; CPU: AMD (x86-64-v3) | Threads: 16 | RAM: 16384 MB</text>
      <text x="14" y="60" fill="#A5F3FC">&gt; Display Manager: greetd (tuigreet) | Regional: TZ=UTC, Locale=en_US.UTF-8, Keymap=us</text>
      <text x="14" y="78">&gt; Detected 'btrfs' filesystem on /dev/nvme0n1p2 from GParted. Preserving format!</text>
      <text x="14" y="96">&gt; Resolved 138 target packages for deployment.</text>
      <text x="14" y="114">&gt; Downloading package (138/138): zram-generator-1.2.1-1-x86_64</text>
      <text x="14" y="132">&gt; (45/138) installing hyprland (0.45.2-1)</text>
      <text x="14" y="150">&gt; (94/138) installing linux-cachyos (6.12.4-1)</text>
      <text x="14" y="168">&gt; (5/14) Creating system user accounts...</text>
      <text x="14" y="186">&gt; [Kestrel Guard] Installing standalone Rust /usr/local/bin/kestrel-doctor...</text>
      <text x="14" y="204" fill="#06B6D4">&gt; Generating UUID-pinned /etc/fstab with space_cache=v2...</text>
    </g>
  </g>

  <!-- Fault / Action Buttons -->
  <g transform="translate(245, 460)">
    <rect x="0" y="0" width="200" height="42" rx="6" fill="transparent" stroke="#06B6D4" stroke-width="1.5" />
    <text x="100" y="26" fill="#A5F3FC" font-size="13" font-weight="600" text-anchor="middle">Export Log to USB</text>

    <rect x="220" y="0" width="200" height="42" rx="6" fill="url(#cyanGrad2)" />
    <text x="320" y="26" fill="#000000" font-size="13" font-weight="700" text-anchor="middle">Close Installer</text>
  </g>
</svg>
</div>
</details>

---

## <img src="https://api.iconify.design/lucide/compass.svg?color=%2306b6d4" width="24" height="24" align="absmiddle" /> 3. Step-by-Step Graphical Installation Walkthrough

Once the ISO boots into the `cage` Wayland compositor, the Kestrel Arch GUI guides you through a validated state machine. Here is what happens at every step:

### <img src="https://api.iconify.design/lucide/play-circle.svg?color=%2314b8a6" width="18" height="18" align="absmiddle" /> Step 0: Home Screen (`active_step == 0`)
* **Begin Installation:** Starts the fresh OS provisioning flow (`Step 1`).
* **Repair System:** Launches the non-destructive **Automated System Recovery** scanner (`Step 70`), which probes all internal drives for existing Arch Linux, CachyOS, or Kestrel installations.

---

### <img src="https://api.iconify.design/lucide/cloud-cog.svg?color=%2314b8a6" width="18" height="18" align="absmiddle" /> Step 1 & Step 2: Deployment Mode & Wi-Fi Provisioning
1. **Select Installation Mode (`Step 1`):**
   * **1. Online (Download Latest):** Verifies internet connectivity (`ping -c 1 -W 2 archlinux.org`). If an active Ethernet or pre-existing connection is found, Kestrel skips straight to **Step 3**; otherwise, it opens the **Wi-Fi Connection Manager (`Step 2`)**.
   * **2. Offline (Fast, Local Cache):** Available on the Offline ISO (`/opt/offline_cache`). Operates completely air-gapped, pre-selecting **Falkon** and **SDDM**, and immediately jumps to **Step 3**.
2. **Wi-Fi Connection Manager (`Step 2`):**
   * Uses `iwctl` in a background thread to scan nearby SSIDs without freezing the UI.
   * Click your network in the scroll view, enter your WPA2/WPA3 passphrase (or leave blank for open networks), and click **Connect & Continue**.
   * During installation, `engine.rs` automatically copies your authenticated `/var/lib/iwd/*.psk` profile into the target system and configures NetworkManager to use the `iwd` backend so you never have to re-type your Wi-Fi password after rebooting.

---

### <img src="https://api.iconify.design/lucide/hard-drive.svg?color=%2314b8a6" width="18" height="18" align="absmiddle" /> Step 3 & Step 30–33: Target Drive & Partitioning Strategy
1. **Drive Selection (`Step 3`):**
   * Choose your target disk (`/dev/nvme*`, `/dev/sd*`, or `/dev/vd*`).
   * The **PartitionVisualizer** renders a proportional, color-coded bar of all existing partitions on that drive (`NAME`, `FSTYPE`, and `SIZE`).
2. **Partitioning Strategy (`Step 30`):**
   * **Option 1 — Wipe Disk (`Step 31`):**
     * Select **ext4** or **btrfs** as your base filesystem.
     * On **UEFI** systems, Kestrel creates a GPT partition table with a `512 MiB` FAT32 EFI System Partition (`esp` flag enabled) and assigns the remaining space to `/`.
     * On **Legacy BIOS** systems, Kestrel creates an MBR (`msdos`) partition table with a `512 MiB` FAT32 `/boot` partition (`boot` flag enabled for Lenovo/Dell BIOS compatibility) and a primary root partition.
   * **Option 2 — Replace Partition (`Step 32`):**
     * Ideal for dual-booting alongside Windows. Select the specific partition you want to replace from the dropdown, choose `ext4` or `btrfs`, and Kestrel will format *only* that partition while preserving all other partitions on the disk.
   * **Option 3 — Advanced Partition Manager (`Step 33`):**
     * Click **Launch GParted** to create, resize, or format partitions manually.
     * When you close GParted, Kestrel automatically rescans the drive and updates the table.
     * Assign your **Root (`/`) Partition** and **EFI (`/boot`) Partition** from the dropdowns.
     * **Superblock Preservation:** `engine.rs` inspects your Root partition via `blkid`/`lsblk`. If you formatted it as `btrfs`, `ext4`, `xfs`, or `f2fs` inside GParted, Kestrel preserves your exact filesystem and mounts `btrfs` with `noatime,compress=zstd:3`.

---

### <img src="https://api.iconify.design/lucide/user-check.svg?color=%2314b8a6" width="18" height="18" align="absmiddle" /> Step 4: Identity & Regional Setup
Configure your system credentials and localization on a single unified screen:
* **System Hostname & Username:** Validates that neither field is empty, creates your user in the `wheel` group, configures `/etc/sudoers.d/wheel` (`0440` permissions), and populates custom colorized Bash aliases in `~/.bashrc`.
* **User Password & Optional Root Password:** Piped directly over `stdin` to `chpasswd` inside the isolated chroot (never exposed in process arguments). If Root Password is left blank, it defaults to your User Password.
* **Timezone, System Locale & Keyboard Layout:** Configures `/etc/localtime`, hardware clock (`hwclock --systohc`), `/etc/locale.gen`, `/etc/locale.conf`, `/etc/vconsole.conf` (`KEYMAP=...`), and `/etc/X11/xorg.conf.d/00-keyboard.conf`.

---

### <img src="https://api.iconify.design/lucide/layers-3.svg?color=%2314b8a6" width="18" height="18" align="absmiddle" /> Step 5, 51, 510 & 511: Browser, Workspace & Greeter Selection
1. **Web Browser (`Step 5`):** Choose between **Zen Browser**, **LibreWolf**, **Firefox**, **Brave**, or **Falkon**.
2. **Desktop Environment (`Step 51`):** Choose from **17 workspaces** (Hyprland, KDE Plasma 6, XFCE, GNOME, Sway, i3-wm, Cinnamon, Niri, Qtile, Wayfire, bspwm, Budgie, Cosmic Epoch, LXDE, LXQt, MATE, or Openbox).
3. **Display Manager / Greeter (`Step 510` — Online Mode):**
   * Select **SDDM**, **LightDM**, **greetd**, **Ly**, or **GDM**.
4. **Greeter Visual Variant (`Step 511` — When LightDM or greetd is Selected):**
   * If you selected **LightDM**, choose between:
     * **`lightdm-slick-greeter`**: Clean, corporate-grade mouse-driven UI.
     * **`lightdm-mini-greeter`**: Ultra-minimalist single-line password prompt centered over your wallpaper.
   * If you selected **greetd**, choose between:
     * **`tuigreet`**: Retro-futuristic terminal UI (`--time --remember --remember-session --asterisks`).
     * **`gtkgreet / wlgreet`**: Graphical Wayland frontend launched via `cage -s -- gtkgreet -l`.

---

### <img src="https://api.iconify.design/lucide/Cpu.svg?color=%2314b8a6" width="18" height="18" align="absmiddle" /> Step 52 & Step 6: Boot Manager, Hyper-Performance Matrix & Execution
1. **Bootloader Selection (`Step 52`):**
   * Choose **GRUB**, **Limine**, **systemd-boot** *(UEFI only)*, or **rEFInd** *(UEFI only)*.
2. **Hyper-Performance Matrix Checkbox:**
   * Configures `/etc/systemd/zram-generator.conf` (`zram-size = ram / 2`, `compression-algorithm = zstd`).
   * Scales `/etc/makepkg.conf` (`MAKEFLAGS="-j<threads>"`) to your exact CPU thread count and enables multi-threaded `zstd -T0` package compression.
   * Enables `earlyoom.service`, `scx.service` (if present), and `fstrim.timer` (for non-rotational SSDs/NVMe).
3. **Live Execution (`Step 6`):**
   * Click **Initialize Protocol** to start the pure-Rust engine.
   * Click **▶ View Deployment Logs** at any time to open the scrollable `TextEdit` log viewer and inspect the entire installation history from line 1.

---

## <img src="https://api.iconify.design/lucide/life-buoy.svg?color=%2306b6d4" width="24" height="24" align="absmiddle" /> 4. In-Place System Recovery (Step 70 & CLI)

If a Windows update overwrites your EFI partition or a power loss interrupts a system update, Kestrel can repair your installation in-place without touching `/home`:

### Graphical Recovery (`Step 70`)
1. Boot the Kestrel Arch USB and click **Repair System** on the Home Screen.
2. Kestrel scans all connected drives (automatically mounting Btrfs `@` subvolumes read-only) and lists detected **Arch Linux**, **CachyOS**, and **Kestrel Arch** installations.
3. Select your target installation, EFI partition (if UEFI), and Bootloader (`GRUB`, `Limine`, `systemd-boot`, or `rEFInd`), then click **Execute Repair**.

### Headless CLI Recovery
You can also invoke the repair engine directly from a TTY or over SSH:
```bash
sudo /usr/local/bin/kestrel-gui --repair <root_partition> <os_id> <kernel> <bootloader> [efi_partition]

# Example (UEFI NVMe CachyOS with Limine):
sudo /usr/local/bin/kestrel-gui --repair /dev/nvme0n1p2 cachyos linux-cachyos Limine /dev/nvme0n1p1
```

---

## <img src="https://api.iconify.design/lucide/file-search.svg?color=%2306b6d4" width="24" height="24" align="absmiddle" /> 5. Troubleshooting & USB Log Diagnostics

### Exporting Diagnostic Logs on Fault
If a mirror timeout or hardware error interrupts deployment on **Step 6**:
1. **`TransactionalGuard` Automatic Unwind:** Kestrel immediately unmounts all target filesystems in reverse order (`MNT_DETACH`) and disables swap so your disk is never left in a locked state.
2. **1-Click USB Export:** Click the **Export Log to USB** button. Kestrel automatically scans for removable USB partitions (`lsblk -lno PATH,RM,FSTYPE,MOUNTPOINT`), mounts your flash drive, writes the complete un-truncated `kestrel-install.log` to the USB drive (as well as `/tmp/kestrel-install.log` and `/root/kestrel-install.log`), and prints the exact file path in the status bar.