<div align="center">
  <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1000 1000" width="100%" height="100%">
  <defs>
    <!-- Arch Triangle Gradients -->
    <linearGradient id="archLeft" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#2297d5" />
      <stop offset="100%" stop-color="#1982bc" />
    </linearGradient>
    <linearGradient id="archRight" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#1476ad" />
      <stop offset="100%" stop-color="#1c88c4" />
    </linearGradient>
    <linearGradient id="archInnerRight" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#0d426b" />
      <stop offset="100%" stop-color="#0a3556" />
    </linearGradient>

    <!-- Kestrel Gradients -->
    <linearGradient id="slateDark" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#334152" />
      <stop offset="100%" stop-color="#434d59" />
    </linearGradient>
    <linearGradient id="wingBlue" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#3b6992" />
      <stop offset="100%" stop-color="#4877a1" />
    </linearGradient>
    <linearGradient id="bellyTan" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#a59d96" />
      <stop offset="100%" stop-color="#8d847c" />
    </linearGradient>
  </defs>

  <!-- ==================== ARCH LINUX TRIANGLE ==================== -->
  <!-- Top Peak Left Facet -->
  <polygon points="485,130 383,328 485,388" fill="url(#archLeft)" />
  <!-- Top Peak Right Facet -->
  <polygon points="485,130 485,388 558,490 666,473" fill="url(#archRight)" />

  <!-- Bottom-Left Leg -->
  <polygon points="274,530 68,902 382,638 338,554" fill="url(#archLeft)" />
  <polygon points="68,902 222,772 288,615" fill="#1778b0" />

  <!-- Bottom-Right Leg (Dark Inner Shadow & Outer Blue) -->
  <polygon points="562,718 648,655 734,869 592,825" fill="url(#archInnerRight)" />
  <polygon points="648,655 733,596 838,786 725,745 872,848 930,952 734,869" fill="url(#archRight)" />

  <!-- ==================== THE KESTREL ==================== -->
  <!-- Main Dark Slate Silhouette / Base Frame -->
  <path d="M 45,155 
           L 480,406 
           L 552,515 
           L 675,495 
           C 720,502 752,525 768,555 
           C 774,568 773,582 770,592 
           C 755,578 738,576 716,584 
           L 592,690 
           L 405,752 
           L 377,828 
           L 285,852 
           L 42,952 
           L 412,642 
           L 343,530 
           L 426,552 
           C 295,515 195,478 142,415 
           L 395,495 
           C 245,425 125,365 70,275 
           L 365,428 
           C 210,335 90,260 45,155 Z" 
        fill="url(#slateDark)" />

  <!-- Inner Wing Blue Facets -->
  <polygon points="338,348 465,425 574,552 465,632 485,595 446,606 456,574" fill="url(#wingBlue)" />
  <polygon points="392,732 508,595 574,552 435,705" fill="#325c82" />
  <polygon points="556,535 668,515 620,552 574,552" fill="#2980b9" />

  <!-- Breast, Neck & Head Tan Facets -->
  <!-- Upper Throat / Cheek with Falcon Malar Stripe Cutout -->
  <path d="M 574,552 
           L 668,515 
           L 695,542 
           L 712,535 
           L 725,522 
           L 750,545 
           C 725,548 702,556 680,572 
           L 574,666 Z" 
        fill="url(#bellyTan)" />

  <!-- Lower Belly Facet -->
  <polygon points="392,732 574,552 574,666" fill="#948b84" />

  <!-- Tail Feather Highlights -->
  <polygon points="105,918 395,680 375,715" fill="#466885" />
  <polygon points="225,872 385,725 352,785 268,856" fill="#466885" />
  <polygon points="295,848 360,762 332,838" fill="#9c948d" />
</svg>

  <h1>Kestrel Arch Deployment &amp; Recovery Engine</h1>
  
  <p><strong>Arch Linux. Memory-Safe. Hardware-Aware. Deployed in Under 3 Minutes.</strong></p>

  <!-- PRIMARY ARCHITECTURE & LANGUAGE SVG BADGES -->
  <p>
    <a href="https://www.rust-lang.org/"><img src="https://img.shields.io/badge/Core_Engine-100%25_Native_Rust-dea584?style=for-the-badge&logo=rust&logoColor=white" alt="Rust Engine" /></a>
    <a href="https://slint.dev/"><img src="https://img.shields.io/badge/Frontend-Slint_1.7.2_UI-06B6D4?style=for-the-badge&logo=slint&logoColor=white" alt="Slint GUI" /></a>
    <a href="https://wayland.freedesktop.org/"><img src="https://img.shields.io/badge/Compositor-Cage_Wayland-FFBC00?style=for-the-badge&logo=wayland&logoColor=black" alt="Wayland Kiosk" /></a>
    <a href="https://archlinux.org/"><img src="https://img.shields.io/badge/Base-Arch_Linux_Rolling-1793d1?style=for-the-badge&logo=arch-linux&logoColor=white" alt="Arch Linux" /></a>
  </p>

  <!-- KERNEL, SCHEDULER & REPOSITORY SVG BADGES -->
  <p>
    <a href="https://cachyos.org/"><img src="https://img.shields.io/badge/Kernel-CachyOS_BORE_%2F_Mainline-10B981?style=for-the-badge&logo=linux&logoColor=white" alt="Kernel" /></a>
    <a href="https://github.com/sched-ext/scx"><img src="https://img.shields.io/badge/Schedulers-sched__ext_(scx)-8B5CF6?style=for-the-badge&logo=linux&logoColor=white" alt="Schedulers" /></a>
    <a href="https://aur.chaotic.cx/"><img src="https://img.shields.io/badge/Repository-Chaotic--AUR_Preconfigured-EF4444?style=for-the-badge&logo=arch-linux&logoColor=white" alt="Chaotic AUR" /></a>
    <a href="https://dioxuslabs.com/"><img src="https://img.shields.io/badge/Web_Portal-Dioxus_WASM-00B4D8?style=for-the-badge&logo=webassembly&logoColor=white" alt="Web UI" /></a>
  </p>

  <!-- CI/CD, HOSTING & SECURITY SVG BADGES -->
  <p>
    <a href="https://github.com/Kestrel-Arch/Kestrel-Installer/actions"><img src="https://img.shields.io/github/actions/workflow/status/Kestrel-Arch/Kestrel-Installer/build.yml?branch=main&style=for-the-badge&label=Offline%20ISO%20CI&logo=githubactions&logoColor=white" alt="Offline ISO CI" /></a>
    <a href="https://github.com/Kestrel-Arch/Kestrel-Installer/actions"><img src="https://img.shields.io/github/actions/workflow/status/Kestrel-Arch/Kestrel-Installer/build-online.yml?branch=main&style=for-the-badge&label=Online%20ISO%20CI&logo=githubactions&logoColor=white" alt="Online ISO CI" /></a>
    <a href="https://huggingface.co/"><img src="https://img.shields.io/badge/CDN-Hugging_Face_Datasets-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face CDN" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-AGPL_v3-3B82F6?style=for-the-badge&logo=gnu&logoColor=white" alt="License" /></a>
  </p>

  <br />

  <p>
    <a href="#overview"><img src="https://api.iconify.design/lucide/layers.svg?color=%2306b6d4" width="16" height="16" align="absmiddle" /> <strong>Overview</strong></a> &nbsp;&bull;&nbsp;
    <a href="#system-architecture--execution-pipeline"><img src="https://api.iconify.design/lucide/cpu.svg?color=%2306b6d4" width="16" height="16" align="absmiddle" /> <strong>Architecture</strong></a> &nbsp;&bull;&nbsp;
    <a href="#core-engine-capabilities-enginers"><img src="https://api.iconify.design/lucide/zap.svg?color=%2306b6d4" width="16" height="16" align="absmiddle" /> <strong>Core Rust Engine</strong></a> &nbsp;&bull;&nbsp;
    <a href="#the-complete-software--workspace-matrix"><img src="https://api.iconify.design/lucide/layout-grid.svg?color=%2306b6d4" width="16" height="16" align="absmiddle" /> <strong>Software Matrix</strong></a> &nbsp;&bull;&nbsp;
    <a href="#legacy-hardware-revival--optimization-matrix"><img src="https://api.iconify.design/lucide/shield-check.svg?color=%2306b6d4" width="16" height="16" align="absmiddle" /> <strong>Legacy Revival</strong></a> &nbsp;&bull;&nbsp;
    <a href="#in-place-recovery--self-healing-alpm-guard"><img src="https://api.iconify.design/lucide/activity.svg?color=%2306b6d4" width="16" height="16" align="absmiddle" /> <strong>Self-Healing &amp; Recovery</strong></a> &nbsp;&bull;&nbsp;
    <a href="#deployment--cli-operations"><img src="https://api.iconify.design/lucide/terminal.svg?color=%2306b6d4" width="16" height="16" align="absmiddle" /> <strong>Deployment Guide</strong></a>
  </p>
</div>

---

## <img src="https://api.iconify.design/lucide/layers.svg?color=%2306b6d4" width="24" height="24" align="absmiddle" /> Overview

**Kestrel Arch** is an automated, hardware-aware Arch Linux provisioning platform and in-place rescue engine. Unlike traditional Electron-based installers (which consume hundreds of megabytes of RAM) or brittle linear Bash scripts (which fail silently when upstream CLI output formats change), Kestrel Arch is engineered from the ground up in **memory-safe Rust (`engine.rs`, `main.rs`, and `kestrel-doctor.rs`)** paired with a hardware-accelerated **Slint 1.7.2 GUI** running natively on **Wayland** via the `cage` kiosk compositor.

It scales dynamically from bleeding-edge **`x86-64-v4` (AVX-512) and `x86-64-v3` (AVX2)** workstations all the way down to **2010-era Legacy BIOS and early UEFI laptops** (such as the **Lenovo G560 / G560e** and **Dell Inspiron 15R 5537**) with as little as 2 GB of RAM.

### <img src="https://api.iconify.design/lucide/git-compare.svg?color=%2314b8a6" width="20" height="20" align="absmiddle" /> Architectural Comparison Matrix

| Subsystem | Legacy Bash / Calamares Installers | Kestrel Arch Native Rust Engine (`v0.2.0`) |
| :--- | :--- | :--- |
| **Provisioning Backend** | Fragile `.sh` scripts (`install.sh`) piped over `stdout` | **100% Native Rust (`engine.rs`)** using `nix`, `sysinfo`, `regex`, and `serde` |
| **GUI Memory Footprint** | 350 MB – 800 MB (Electron / Python-Qt) | **< 25 MB RAM** (`opt-level = "z"`, `lto = true`, `strip = true` Slint binary) |
| **Mid-Install Crash Recovery** | Leaves `/mnt` dirty, locked, and half-mounted | **`TransactionalGuard` (`Drop` trait)** auto-unmounts (`MNT_DETACH`) and disables swap |
| **Chroot Isolation** | Standard `arch-chroot` shell wrapper | **Kernel Namespace Isolation (`CLONE_NEWNS`)** + `MS_PRIVATE` + `umask(0o022)` + `chroot` |
| **Manual GParted Formatting** | Overwrites custom Btrfs partitions with `ext4` | **Superblock Probing (`blkid`/`lsblk`)** respects existing `btrfs`, `ext4`, `xfs`, and `f2fs` |
| **Post-Update Boot Protection** | None (interrupted `pacman -Syu` breaks boot) | **Standalone Rust `kestrel-doctor` Binary** auto-verifies and rebuilds missing initramfs images |
| **Fault Diagnostics** | Lost upon reboot | **1-Click USB Log Exporter** mounts removable drives and writes `kestrel-install.log` |

---

## <img src="https://api.iconify.design/lucide/cpu.svg?color=%2306b6d4" width="24" height="24" align="absmiddle" /> System Architecture & Execution Pipeline

<p>
  <img src="https://img.shields.io/badge/IPC_Channel-std::sync::mpsc-dea584?style=flat-square&logo=rust&logoColor=white" alt="MPSC" />
  <img src="https://img.shields.io/badge/Namespace_Isolation-CLONE__NEWNS_%2B_MS__PRIVATE-06B6D4?style=flat-square&logo=linux&logoColor=white" alt="Namespace" />
  <img src="https://img.shields.io/badge/Manifest_Serialization-Serde_TOML-10B981?style=flat-square&logo=toml&logoColor=white" alt="TOML" />
</p>

Kestrel decouples the graphical event loop from system provisioning using asynchronous thread-safe channels (`std::sync::mpsc`). Every user choice is compiled into a strictly typed `DeploymentManifest` struct and validated *before* a single sector on the target disk is modified.

```text
┌──────────────────────────────────────────────────────────────────────────────────────────┐
│                          KESTREL ARCH PURE-RUST EXECUTION PIPELINE                       │
└──────────────────────────────────────────────────────────────────────────────────────────┘
                                             │
               [ ISO Boot / Live Arch USB ] ─┴─► [ ZRAM Gatekeeper (<4GB RAM -> 1.5GB ZRAM) ]
                                             │
                   [ Cage Wayland Compositor (Auto-Pixman Fallback on VM/NVIDIA) ]
                                             │
                        [ Slint 1.7.2 GUI Event Loop (main.rs) ]
                                             │
                        (Typed Serde Struct: DeploymentManifest)
                                             ▼
                         [ DeploymentManifest::validate() Gate ]
                                             │
          ┌──────────────────────────────────┴──────────────────────────────────┐
          ▼                                                                     ▼
[ TransactionalGuard::new("/mnt") ]                                 [ probe_hardware_topology() ]
• Tracks every mounted path in Vec<PathBuf>                         • CPUID: x86-64-v4 / v3 / v2 / v1
• Implements Drop trait for instant rollback                        • PCI Vendor & Device IDs (0x10de, 0x1002, 0x8086)
• Unmounts via MNT_DETACH & runs swapoff -a                         • Disk Rotational Queue -> I/O Scheduler
          │                                                                     │
          └──────────────────────────────────┬──────────────────────────────────┘
                                             ▼
                      [ Storage Provisioner & Superblock Inspector ]
                      • Modes: WipeDisk | ReplacePartition | ManualGParted
                      • Preserves GParted Btrfs/XFS/F2FS/Ext4 superblocks
                      • Mounts Btrfs with noatime,compress=zstd:3
                                             │
                                             ▼
                       [ Regex-Driven Pacstrap Telemetry Streamer ]
                       • Online Mirror Failover (3x Retries + Reflector)
                       • Air-Gapped Offline Cache (/opt/offline_cache)
                       • Real-time (x/y) progress & download milestones
                                             │
                                             ▼
                    [ Isolated Mount Namespace Chroot (run_in_chroot) ]
                    • nix::sched::unshare(CloneFlags::CLONE_NEWNS) + MS_PRIVATE
                    • Sanitizes umask(0o022) & drops into nix::unistd::chroot
                    • Writes /etc/kestrel/deployment.toml receipt
                    • Configures Timezone, Locale, Console & X11 Keymaps
                    • Installs Standalone Rust ALPM Guard (99-kestrel-guard.hook)
                                             │
                                             ▼
                        [ Universal Bootloader Deployment Engine ]
                        • GRUB (UEFI & BIOS) | Limine (UEFI Chainload & BIOS)
                        • systemd-boot (UEFI) | rEFInd (UEFI)
                                             │
                                             ▼
                     [ Guard Cleanup -> sync() -> Safe System Reboot ]
```

### <img src="https://api.iconify.design/lucide/folder-tree.svg?color=%2314b8a6" width="20" height="20" align="absmiddle" /> Repository Directory Structure

```text
Kestrel-Installer/
├── .github/workflows/
│   ├── build.yml                # Automated Offline ISO CI/CD + Hugging Face CDN Upload
│   ├── build-online.yml         # Automated Online Net-Installer ISO CI/CD
│   ├── release-gui.yml          # Standalone kestrel-gui & kestrel-doctor Binary Release CI
│   └── deploy-pages.yml         # Dioxus WebAssembly Landing Page Deployment
├── airootfs/
│   └── gui-src/                 # Native Rust & Slint Workspace
│       ├── Cargo.toml           # Multi-binary manifest (kestrel-gui + kestrel-doctor)
│       ├── build.rs             # Slint UI compile-time code generator
│       ├── src/
│       │   ├── main.rs          # Slint UI controller, Wi-Fi scanner, & MPSC consumer
│       │   ├── engine.rs        # Pure-Rust provisioning, chroot, & repair state machine
│       │   └── bin/
│       │       └── kestrel-doctor.rs # Standalone zero-dependency ALPM boot integrity binary
│       └── ui/
│           ├── installer.slint  # Declarative Slint UI screens & custom widgets
│           ├── logo.png         # Kestrel brand emblem
│           └── fonts/           # Embedded Geomini.ttf & CascadiaCode.ttf typography
├── web/                         # Dioxus 0.5 Rust/WASM Web Portal
├── bootstrap.sh                 # Universal Live ISO Bootstrapper & RAM Gatekeeper
├── packages.x86_64              # Archiso live environment base packages
└── README.md                    # Project overview
```

---

## <img src="https://api.iconify.design/lucide/zap.svg?color=%2306b6d4" width="24" height="24" align="absmiddle" /> Core Engine Capabilities (`engine.rs`)

### <img src="https://api.iconify.design/lucide/microchip.svg?color=%2314b8a6" width="20" height="20" align="absmiddle" /> 1. Native CPUID & Hardware Topology Probing (`probe_hardware_topology`)
Rather than parsing fragile shell pipelines, `engine.rs` queries the CPU and kernel `/sys` hierarchy directly:
* **Instruction Set Microarchitecture Detection:** Uses `std::arch::is_x86_feature_detected!` at runtime to classify the processor:
  * **`x86-64-v4`**: Detects `avx512f` support and deploys `linux-cachyos` and `linux-cachyos-headers`.
  * **`x86-64-v3`**: Detects `avx2` + `bmi2` support and deploys `linux-cachyos` and `linux-cachyos-headers`.
  * **`x86-64-v2` / `x86-64-v1`**: Detects `sse4.2` or baseline x86_64 and safely falls back to the mainline `linux` and `linux-headers` kernel so older CPUs never suffer illegal instruction (`SIGILL`) panics.
* **Storage Queue & I/O Scheduler Tuning:** Inspects `/sys/block/<disk>/queue/rotational` and device prefixes, writing persistent udev rules to `/etc/udev/rules.d/60-kestrel-iosched.rules`:
  * **NVMe Drives (`nvme*`)**: Assigns `none` (noop bypass for multi-queue NVMe).
  * **SATA / AHCI SSDs (`rotational == 0`)**: Assigns `mq-deadline` and enables `fstrim.timer`.
  * **Spinning Hard Drives (`rotational == 1`)**: Assigns the `bfq` (Budget Fair Queueing) scheduler to prevent system-wide I/O starvation.
* **Laptop Power Rail Detection:** Scans `/sys/class/power_supply` for `BAT*` entries and automatically injects `sof-firmware`, `alsa-ucm-conf`, and `power-profiles-daemon`.
* **Virtual Machine Guest Optimization:** Invokes `systemd-detect-virt -q` and automatically provisions `virtualbox-guest-utils`, `xf86-video-vmware`, `xf86-video-qxl`, and `qemu-guest-agent`, plus exports `WLR_NO_HARDWARE_CURSORS=1`, `WLR_RENDERER_ALLOW_SOFTWARE=1`, and `KWIN_FORCE_SW_CURSOR=1` to eliminate invisible Wayland cursors in VirtualBox and QEMU.

### <img src="https://api.iconify.design/lucide/monitor.svg?color=%2314b8a6" width="20" height="20" align="absmiddle" /> 2. Architecture-Aware GPU & Hybrid PRIME Offloading
Kestrel inspects `/sys/bus/pci/devices/*/vendor`, `class` (`0x03*`), and hexadecimal `device` IDs:
* **NVIDIA Architecture Gatekeeper (`0x10de`):** Installs `nvidia`, `nvidia-utils`, and `nvidia-prime` (plus `switcheroo-control` on hybrid Intel/AMD laptops) and appends `nvidia-drm.modeset=1` to the bootloader kernel command line. Crucially, it parses the PCI Device ID in base-16:
  * **Turing, Ampere, Ada & Newer (`dev_id >= 0x1e00`):** Enables fine-grained runtime D3cold power management (`NVreg_DynamicPowerManagement=0x02`) and writes PCI power-control udev rules (`/etc/udev/rules.d/80-nvidia-pm.rules`).
  * **Pascal & Older (`dev_id < 0x1e00`, e.g., GTX 10-series):** Restricts power management to `NVreg_DynamicPowerManagement=0x01`, preventing the boot freezes and display manager crashes caused by forcing `0x02` on pre-Turing silicon.
* **AMD (`0x1002`) & Intel (`0x8086`) Graphics:** Provisions `xf86-video-amdgpu` and `intel-media-driver` (or legacy `crocus`/`i965` drivers on Gen 4–7.5 Intel GPUs) automatically when matching PCI classes are present.

### <img src="https://api.iconify.design/lucide/hard-drive.svg?color=%2314b8a6" width="20" height="20" align="absmiddle" /> 3. Superblock-Preserving Storage Engine & Partition Visualizer
Kestrel supports three distinct partitioning strategies with a real-time color-coded `PartitionVisualizer` in Slint:
1. **Wipe Disk (`PartitionStrategy::WipeDisk`):**
   * **UEFI Mode:** Builds a fresh GPT table with a `512 MiB` FAT32 EFI System Partition (`esp` flag on) and allocates the remaining space to the root filesystem.
   * **Legacy BIOS Mode:** Builds an MBR (`msdos`) table with a `512 MiB` FAT32 `/boot` partition (`boot` flag on) and a primary root partition.
2. **Replace Partition (`PartitionStrategy::ReplacePartition`):** Formats only the user-selected partition while leaving Windows or data partitions untouched, and enforces the active `boot` flag on Legacy BIOS systems.
3. **Manual / GParted Mode (`PartitionStrategy::ManualGParted`):** Launches `gparted` directly from the GUI and refreshes the partition table on exit. During installation, `detect_partition_fstype` queries `blkid` and `lsblk`—if you formatted your partition as **`btrfs`**, **`ext4`**, **`xfs`**, or **`f2fs`** in GParted, Kestrel preserves your exact filesystem instead of overwriting it, mounting `btrfs` volumes with `noatime,compress=zstd:3` and generating a UUID-pinned `/etc/fstab` with `space_cache=v2`.

---

## <img src="https://api.iconify.design/lucide/layout-grid.svg?color=%2306b6d4" width="24" height="24" align="absmiddle" /> The Complete Software & Workspace Matrix

### <img src="https://api.iconify.design/lucide/app-window.svg?color=%2314b8a6" width="20" height="20" align="absmiddle" /> 17 Desktop Environments & Window Managers
Every workspace is provisioned with its matching XDG Desktop Portal, Polkit authentication agent, terminal emulator, and file manager (`thunar` + `gvfs` or `dolphin`):

| ID | Workspace | Category | Core Packages Provisioned by `engine.rs` | Offline ISO | Online ISO |
| :-: | :--- | :--- | :--- | :-: | :-: |
| **1** | **Hyprland** | Wayland Dynamic Tiler | `hyprland`, `waybar`, `kitty`, `rofi-wayland`, `xdg-desktop-portal-hyprland`, `polkit-kde-agent`, `thunar`, `gvfs` | <img src="https://api.iconify.design/lucide/check-circle-2.svg?color=%2310b981" width="18" height="18" alt="Supported" /> | <img src="https://api.iconify.design/lucide/check-circle-2.svg?color=%2310b981" width="18" height="18" alt="Supported" /> |
| **2** | **KDE Plasma 6** | Full Wayland Desktop | `plasma-desktop`, `plasma-workspace`, `plasma-nm`, `power-profiles-daemon`, `kscreen`, `konsole`, `dolphin`, `ark`, `kate`, `spectacle`, `sddm-kcm` | <img src="https://api.iconify.design/lucide/check-circle-2.svg?color=%2310b981" width="18" height="18" alt="Supported" /> | <img src="https://api.iconify.design/lucide/check-circle-2.svg?color=%2310b981" width="18" height="18" alt="Supported" /> |
| **3** | **XFCE 4.18+** | Lightweight Desktop | `xfce4`, `xfce4-goodies`, `xfce4-terminal` | <img src="https://api.iconify.design/lucide/check-circle-2.svg?color=%2310b981" width="18" height="18" alt="Supported" /> | <img src="https://api.iconify.design/lucide/check-circle-2.svg?color=%2310b981" width="18" height="18" alt="Supported" /> |
| **4** | **GNOME 46+** | Modern Touch Desktop | `gnome`, `gnome-tweaks`, `gdm` | <img src="https://api.iconify.design/lucide/minus-circle.svg?color=%236b7280" width="18" height="18" alt="Online Only" /> | <img src="https://api.iconify.design/lucide/check-circle-2.svg?color=%2310b981" width="18" height="18" alt="Supported" /> |
| **5** | **Sway** | Wlroots Tiling WM | `sway`, `swaybg`, `swaylock`, `swayidle`, `waybar`, `kitty`, `rofi-wayland`, `xdg-desktop-portal-wlr`, `polkit-kde-agent`, `thunar`, `gvfs` | <img src="https://api.iconify.design/lucide/minus-circle.svg?color=%236b7280" width="18" height="18" alt="Online Only" /> | <img src="https://api.iconify.design/lucide/check-circle-2.svg?color=%2310b981" width="18" height="18" alt="Supported" /> |
| **6** | **i3-wm** | X11 Manual Tiler | `i3-wm`, `i3status`, `i3lock`, `dmenu`, `kitty`, `picom`, `feh`, `polkit-gnome`, `thunar`, `gvfs` | <img src="https://api.iconify.design/lucide/minus-circle.svg?color=%236b7280" width="18" height="18" alt="Online Only" /> | <img src="https://api.iconify.design/lucide/check-circle-2.svg?color=%2310b981" width="18" height="18" alt="Supported" /> |
| **7** | **Cinnamon** | Traditional Desktop | `cinnamon`, `nemo-fileroller`, `gnome-terminal` | <img src="https://api.iconify.design/lucide/minus-circle.svg?color=%236b7280" width="18" height="18" alt="Online Only" /> | <img src="https://api.iconify.design/lucide/check-circle-2.svg?color=%2310b981" width="18" height="18" alt="Supported" /> |
| **8** | **Niri** | Scrollable Wayland Tiler | `niri`, `waybar`, `kitty`, `rofi-wayland`, `xdg-desktop-portal-gnome`, `polkit-kde-agent`, `thunar`, `gvfs` | <img src="https://api.iconify.design/lucide/minus-circle.svg?color=%236b7280" width="18" height="18" alt="Online Only" /> | <img src="https://api.iconify.design/lucide/check-circle-2.svg?color=%2310b981" width="18" height="18" alt="Supported" /> |
| **9** | **Qtile** | Python Tiling WM | `qtile`, `kitty`, `rofi-wayland`, `xdg-desktop-portal-wlr`, `polkit-kde-agent`, `thunar`, `gvfs` | <img src="https://api.iconify.design/lucide/minus-circle.svg?color=%236b7280" width="18" height="18" alt="Online Only" /> | <img src="https://api.iconify.design/lucide/check-circle-2.svg?color=%2310b981" width="18" height="18" alt="Supported" /> |
| **10** | **Wayfire** | 3D Wlroots Compositor | `wayfire`, `wayfire-plugins-extra`, `kitty`, `rofi-wayland`, `xdg-desktop-portal-wlr`, `polkit-kde-agent`, `thunar`, `gvfs` | <img src="https://api.iconify.design/lucide/minus-circle.svg?color=%236b7280" width="18" height="18" alt="Online Only" /> | <img src="https://api.iconify.design/lucide/check-circle-2.svg?color=%2310b981" width="18" height="18" alt="Supported" /> |
| **11** | **bspwm** | Binary Space Partition WM | `bspwm`, `sxhkd`, `kitty`, `dmenu`, `picom`, `feh`, `polkit-gnome`, `thunar`, `gvfs` | <img src="https://api.iconify.design/lucide/minus-circle.svg?color=%236b7280" width="18" height="18" alt="Online Only" /> | <img src="https://api.iconify.design/lucide/check-circle-2.svg?color=%2310b981" width="18" height="18" alt="Supported" /> |
| **12** | **Budgie** | Modern GTK Desktop | `budgie-desktop` | <img src="https://api.iconify.design/lucide/minus-circle.svg?color=%236b7280" width="18" height="18" alt="Online Only" /> | <img src="https://api.iconify.design/lucide/check-circle-2.svg?color=%2310b981" width="18" height="18" alt="Supported" /> |
| **13** | **Cosmic Epoch** | System76 Rust Desktop | `cosmic` | <img src="https://api.iconify.design/lucide/minus-circle.svg?color=%236b7280" width="18" height="18" alt="Online Only" /> | <img src="https://api.iconify.design/lucide/check-circle-2.svg?color=%2310b981" width="18" height="18" alt="Supported" /> |
| **14** | **LXDE** | Ultra-Light Legacy X11 | `lxde-common`, `lxsession`, `openbox` | <img src="https://api.iconify.design/lucide/minus-circle.svg?color=%236b7280" width="18" height="18" alt="Online Only" /> | <img src="https://api.iconify.design/lucide/check-circle-2.svg?color=%2310b981" width="18" height="18" alt="Supported" /> |
| **15** | **LXQt** | Lightweight Qt Desktop | `lxqt`, `lxqt-session` | <img src="https://api.iconify.design/lucide/minus-circle.svg?color=%236b7280" width="18" height="18" alt="Online Only" /> | <img src="https://api.iconify.design/lucide/check-circle-2.svg?color=%2310b981" width="18" height="18" alt="Supported" /> |
| **16** | **MATE** | Classic GNOME 2 Fork | `mate`, `mate-extra` | <img src="https://api.iconify.design/lucide/minus-circle.svg?color=%236b7280" width="18" height="18" alt="Online Only" /> | <img src="https://api.iconify.design/lucide/check-circle-2.svg?color=%2310b981" width="18" height="18" alt="Supported" /> |
| **17** | **Openbox** | Stacking Window Manager | `openbox`, `obconf`, `tint2`, `kitty`, `dmenu`, `feh` | <img src="https://api.iconify.design/lucide/minus-circle.svg?color=%236b7280" width="18" height="18" alt="Online Only" /> | <img src="https://api.iconify.design/lucide/check-circle-2.svg?color=%2310b981" width="18" height="18" alt="Supported" /> |

---

### <img src="https://api.iconify.design/lucide/key-round.svg?color=%2314b8a6" width="20" height="20" align="absmiddle" /> Display Managers (Greeters) & Custom Variant Engine
Kestrel provides dedicated configuration generators (`configure_greeter_files` in `engine.rs`) for 5 display managers and their visual variants:

| Display Manager | Supported Variants | Auto-Generated Configuration File | Details & Target Use Case |
| :--- | :--- | :--- | :--- |
| **SDDM** | `Default` (Qt6 / QML) | `sddm.service` enabled | Default for Offline installs, KDE Plasma 6, and general Wayland/X11 sessions. |
| **LightDM** | &bull; `lightdm-slick-greeter`<br>&bull; `lightdm-mini-greeter` | `/etc/lightdm/lightdm.conf` (`greeter-session=...`) | **Slick Greeter:** Clean, corporate-grade mouse-driven UI.<br>**Mini Greeter:** Ultra-minimalist single-line password box centered over your wallpaper. |
| **greetd** | &bull; `tuigreet`<br>&bull; `gtkgreet / wlgreet` (`cage -s`) | `/etc/greetd/config.toml` & `/etc/greetd/environments` | **tuigreet:** Retro-futuristic TUI login (`--time --remember --remember-session --asterisks`).<br>**gtkgreet / wlgreet:** Wayland graphical greeters launched inside `cage -s -- gtkgreet -l`. |
| **Ly** | `Default` (TUI Console) | `ly.service` enabled | Ultra-low memory ncurses-style TTY login manager. |
| **GDM** | `Default` (GNOME) | `gdm.service` enabled | Official GNOME Display Manager. |

---

### <img src="https://api.iconify.design/lucide/disc.svg?color=%2314b8a6" width="20" height="20" align="absmiddle" /> Boot Managers & Multi-Boot Chainloading
Kestrel automatically filters out UEFI-only bootloaders when booted on Legacy BIOS hardware so users can never accidentally brick a BIOS installation:

* **GRUB (`BootloaderType::Grub`):** Supports both UEFI (`--target=x86_64-efi --efi-directory=/boot --bootloader-id=KestrelArch`) and Legacy BIOS (`--target=i386-pc`), automatically enabling `os-prober` (`GRUB_DISABLE_OS_PROBER=false`) to detect Windows and other Linux distributions.
* **Limine (`BootloaderType::Limine`):** Universal UEFI and Legacy BIOS deployment (`limine bios-install`). On UEFI systems, `engine.rs` recursively scans `/boot/EFI/*/*.efi` and automatically generates `(Chainload)` entries inside `/boot/limine.conf` for existing Windows or Linux bootloaders.
* **systemd-boot (`BootloaderType::SystemdBoot`):** Fast, minimalist UEFI boot manager configured via `/boot/loader/loader.conf` and `/boot/loader/entries/arch.conf`.
* **rEFInd (`BootloaderType::Refind`):** Graphical UEFI boot manager with custom UUID kernel options written to `/boot/refind_linux.conf`.

---

### <img src="https://api.iconify.design/lucide/globe.svg?color=%2314b8a6" width="20" height="20" align="absmiddle" /> Web Browsers & Localization Matrix
* **5 Curated Browsers:** Choose between **Zen Browser** (`zen-browser-bin`), **LibreWolf** (`librewolf`), **Firefox** (`firefox`), **Brave** (`brave-bin`), and **Falkon** (`falkon`, pre-cached as the Offline ISO default).
* **Full Regional & Keyboard Provisioning:** Native graphical selectors in Step 4 configure `/etc/localtime` (`ln -sf /usr/share/zoneinfo/...`), hardware clock (`hwclock --systohc`), `/etc/locale.gen`, `/etc/locale.conf`, `/etc/vconsole.conf` (`KEYMAP=...`), and X11 keyboard layout (`/etc/X11/xorg.conf.d/00-keyboard.conf`).

---

## <img src="https://api.iconify.design/lucide/shield-check.svg?color=%2306b6d4" width="24" height="24" align="absmiddle" /> Legacy Hardware Revival & Optimization Matrix

Kestrel Arch was designed to revive aging hardware—such as the **Lenovo G560 / G560e** and **Dell Inspiron 15R 5537**—while simultaneously maxing out modern desktops.

### <img src="https://api.iconify.design/lucide/wrench.svg?color=%2314b8a6" width="20" height="20" align="absmiddle" /> Hardware-Specific Adaptation & Workarounds

| Feature / Subsystem | Modern Hardware Path (`v3`/`v4`, UEFI + TPM 2.0, 8GB+ RAM) | Rust Detection Mechanism (`engine.rs`) | Legacy & Unsupported Machine Workaround (Lenovo G560/G560e & Dell Inspiron 15R 5537) |
| :--- | :--- | :--- | :--- |
| **Live ISO RAM Gatekeeper** | Standard tmpfs live root in RAM | `free -m` check in `bootstrap.sh` for `< 4096 MB` RAM | Automatically loads `zram` module and mounts a **`1536 MB` compressed ZRAM swap device** at priority `32767` plus expands `/run/archiso/cowspace` to `4G`. |
| **CPU Microarchitecture Kernel Selection** | Deploys `linux-cachyos` + `linux-cachyos-headers` (`x86-64-v3`/`v4`) | `is_x86_feature_detected!("avx2")` and `bmi2` check | **Dell 5537 (Haswell `v3`):** Receives `linux-cachyos` + `thermald`.<br>**Lenovo G560e (Pentium `v1`):** Cleanly falls back to mainline `linux` kernel to prevent `SIGILL` crashes. |
| **Btrfs Subvolume Topology (`@`, `@home`, `@snapshots`, `@var_log`, `@pkg`)** | Mounts subvolumes with `noatime,compress=zstd:3,ssd` | Checks `/sys/block/*/queue/rotational == "1"` and `uarch_level == "x86-64-v1"` | Keeps all 5 subvolumes for 1-click rollbacks, but switches mount flags to **`noatime,compress=lz4,autodefrag`** on spinning HDDs or 2-core `v1` CPUs. |
| **Adaptive LUKS2 Full-Disk Encryption** | `argon2id` KDF + `aes-xts-plain64` hardware AES-NI cipher | Checks `/proc/cpuinfo` for `aes` flag and `total_ram_mb >= 4096` | **Dell 5537 (`has_aes`):** Uses `aes-xts-plain64` with `argon2id` capped at `512MB`.<br>**Lenovo G560e (`!has_aes`, 2GB RAM):** Switches to **`--pbkdf pbkdf2` (<1MB RAM) + `--cipher xchacha20,aes-adiantum-plain64`** (5x faster software cipher). |
| **UEFI without TPM 2.0 & Quirky NVRAM Guard** | `systemd-cryptenroll` TPM 2.0 PCR 0+7 auto-unlock | Checks `/sys/firmware/efi` AND `/sys/class/tpm/tpm0/tpm_version_major == "2"` | **Lenovo G560 & Dell 5537 (UEFI + No TPM / TPM 1.2):** Bypasses TPM2 calls, offers USB keyfile unlock, passes `--removable` to `grub-install`, and sets the MBR active `boot` flag on Legacy BIOS. |
| **Intel iGPU Gen 4–7.5 Accelerator** | Installs `intel-media-driver` (`iHD`) for Broadwell (Gen 8+) and newer | Reads `/sys/bus/pci/devices/*/vendor` (`0x8086`) and matches Gen 4–7.5 Device IDs | **Dell 5537 (Haswell HD 4400) & Lenovo G560e (GMA 4500M):** Installs `libva-intel-driver` (`i965`), sets `MESA_LOADER_DRIVER_OVERRIDE=crocus`, and exports `GSK_RENDERER=gl` + `WLR_RENDERER=gles2` for OpenGL 2.1 compatibility. |
| **AMD GCN 1.0 / 2.0 Discrete GPU Unlocker** | Uses native `amdgpu` driver on Polaris/RDNA GPUs | Matches PCI vendor `0x1002` and Southern/Sea Islands Device IDs (`0x6600`–`0x683f`) | **Dell 15R 5537 (Radeon HD 8670M / 8850M):** Injects `radeon.si_support=0 amdgpu.si_support=1 radeon.cik_support=0 amdgpu.cik_support=1` to unlock `amdgpu`, Vulkan (`RADV`), and `switcheroo-control`. |

---

## <img src="https://api.iconify.design/lucide/activity.svg?color=%2306b6d4" width="24" height="24" align="absmiddle" /> In-Place Recovery & Self-Healing ALPM Guard

Rolling-release distributions most commonly break when a power outage or mirror drop interrupts a kernel upgrade (`pacman -Syu`), leaving `/usr/lib/modules/*` out of sync with `/boot/vmlinuz-*` and `/boot/initramfs-*.img`. Kestrel solves this permanently with two native Rust mechanisms:

### <img src="https://api.iconify.design/lucide/shield-alert.svg?color=%2314b8a6" width="20" height="20" align="absmiddle" /> 1. The Standalone Rust Self-Healing ALPM Hook (`kestrel-doctor`)
During every installation and repair, `engine.rs` installs a compiled, zero-dependency Rust binary to `/usr/local/bin/kestrel-doctor` alongside `/etc/pacman.d/hooks/99-kestrel-guard.hook`:
* **Trigger:** Fires automatically on `PostTransaction` whenever `usr/lib/modules/*/vmlinuz` is installed or upgraded.
* **Native `/proc` Lock Inspection:** Scans `/proc/*/comm` for active `pacman` processes; if `/var/lib/pacman/db.lck` exists with no running `pacman` instance, it removes the stale lockfile automatically.
* **Kernel & Initramfs Verification:** Iterates through `/usr/lib/modules/*`, reads each kernel's `pkgbase`, and checks if `/boot/vmlinuz-<pkgbase>` is missing or if `/boot/initramfs-<pkgbase>.img` is missing or zero-byte (`m.len() == 0`). If desynchronized, it copies the fresh `vmlinuz` image to `/boot` and executes `mkinitcpio -p <pkgbase>` automatically.

### <img src="https://api.iconify.design/lucide/life-buoy.svg?color=%2314b8a6" width="20" height="20" align="absmiddle" /> 2. Automated In-Place System Recovery (GUI Step 70 & CLI `--repair`)
If a system is rendered unbootable by a third-party tool or corrupted ESP:
1. **Auto-Discovery (`probe_existing_systems`):** Scans all block devices (`ext4`, `btrfs`, `xfs`, `f2fs`), mounts them read-only (automatically testing `subvol=@` for Btrfs volumes), and inspects `/etc/arch-release`, `/etc/cachyos-release`, and `/etc/kestrel-release`.
2. **Smart Kernel Enforcement:** If a CachyOS installation is detected, the UI automatically locks the recovery kernel to `linux-cachyos`.
3. **5-Stage Non-Destructive Repair (`execute_repair`):**
   * **Stage [1/5]:** Validates UEFI/BIOS compatibility and mounts the target root (with `subvol=@` support) and EFI System Partition to `/mnt/kestrel_repair`.
   * **Stage [2/5]:** Automatically detects network connectivity (initializing Chaotic-AUR keys if online, or falling back to `/opt/offline_cache` if offline) and reinstalls the kernel, headers, `mkinitcpio`, and bootloader packages via `pacstrap`.
   * **Stage [3/5]:** Installs the standalone Rust `kestrel-doctor` ALPM guard and binds `/proc`, `/sys`, `/dev`, `/dev/pts`, `/run`, and `efivarfs`.
   * **Stage [4/5]:** Enters the isolated `CLONE_NEWNS` chroot jail and regenerates all initramfs presets via `mkinitcpio -P`.
   * **Stage [5/5]:** Re-deploys and re-configures `GRUB`, `Limine`, `systemd-boot`, or `rEFInd` without modifying a single personal file in `/home`.

---

## <img src="https://api.iconify.design/lucide/terminal.svg?color=%2306b6d4" width="24" height="24" align="absmiddle" /> Deployment & CLI Operations

### <img src="https://api.iconify.design/lucide/download-cloud.svg?color=%2314b8a6" width="20" height="20" align="absmiddle" /> Method 1: Official Pre-Built ISOs (Hugging Face Global CDN)
Kestrel Arch ISOs are built via GitHub Actions and published directly to our Hugging Face Dataset CDN for unrestricted, maximum-bandwidth downloads:
* **Offline Edition (`Kestrel-Arch(offline).iso`):** Contains a complete pre-indexed local repository (`/opt/offline_cache/kestrel-offline.db.tar.gz`) featuring `linux-cachyos`, `linux`, NVIDIA/AMD/Intel drivers, `grub`/`limine`/`refind`, `falkon`, and **Hyprland, KDE Plasma 6, and XFCE** for 100% air-gapped installations.
* **Online Edition (`Kestrel-Arch(online).iso`):** Lightweight net-installer that ranks the 10 fastest HTTPS mirrors via `reflector` and unlocks all **17 Desktop Environments, 5 Greeters, and 5 Browsers**.

### <img src="https://api.iconify.design/lucide/radio.svg?color=%2314b8a6" width="20" height="20" align="absmiddle" /> Method 2: Universal Bootstrapper (From Any Live Arch Linux ISO)
Boot any standard Arch Linux Live USB, connect to the internet, and run:
```bash
curl -fsSL https://raw.githubusercontent.com/Kestrel-Arch/Kestrel-Installer/main/bootstrap.sh | bash
```
The bootstrapper configures ZRAM swap if needed, expands `/run/archiso/cowspace`, installs `cage` and `gparted`, downloads the latest `kestrel-gui` and `kestrel-doctor` release binaries, and launches the graphical installer (or headless CLI repair mode).

### <img src="https://api.iconify.design/lucide/code-2.svg?color=%2314b8a6" width="20" height="20" align="absmiddle" /> Method 3: Headless CLI Commands (`kestrel-gui` & `kestrel-doctor`)
The compiled Rust binaries support direct CLI invocations for headless recovery and maintenance:

```bash
# Run an in-place headless CLI repair on an existing installation:
sudo /usr/local/bin/kestrel-gui --repair <root_part> <os_id> <kernel> <bootloader> [efi_part]

# Example (UEFI NVMe CachyOS system with Limine):
sudo /usr/local/bin/kestrel-gui --repair /dev/nvme0n1p2 cachyos linux-cachyos Limine /dev/nvme0n1p1

# Example (Legacy BIOS MBR Arch Linux system with GRUB):
sudo /usr/local/bin/kestrel-gui --repair /dev/sda2 arch linux GRUB

# Manually trigger the standalone Rust self-healing boot & initramfs verifier:
sudo /usr/local/bin/kestrel-doctor --doctor
```

---

## <img src="https://api.iconify.design/lucide/hammer.svg?color=%2306b6d4" width="24" height="24" align="absmiddle" /> Local Development & Extreme Binary Compression

### Prerequisites
* **Rust Toolchain:** `rustup default stable`
* **System Libraries (Arch Linux):**
  ```bash
  sudo pacman -S --needed base-devel cmake pkgconf freetype2 fontconfig libx11 libxkbcommon libxcb wayland cage gparted parted btrfs-progs dosfstools e2fsprogs xfsprogs
  ```

### Compiling Both Binaries (`kestrel-gui` & `kestrel-doctor`)
Kestrel utilizes an aggressive LTO and size-optimization matrix in `airootfs/gui-src/Cargo.toml` (`opt-level = "z"`, `lto = true`, `codegen-units = 1`, `panic = "abort"`, `strip = true`) to keep the binary footprint tiny in Live RAM:

```bash
git clone https://github.com/Kestrel-Arch/Kestrel-Installer.git
cd Kestrel-Installer/airootfs/gui-src
cargo build --release
```