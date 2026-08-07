<div align="center">
  <!-- You can replace the src with your actual logo later -->
  <img src="https://raw.githubusercontent.com/eadxm/Kestrel-Arch/main/airootfs/gui-src/ui/logo.png" alt="Kestrel Arch Logo" width="120" />

  # Kestrel Arch Deployment Engine
  
  **Arch Linux. Uncompromised. Deployed in Minutes.**

  [![Rust](https://img.shields.io/badge/Built_with-Rust_&_Slint-e43716?style=for-the-badge&logo=rust)](https://www.rust-lang.org/)
  [![Bash](https://img.shields.io/badge/Engine-Bash-4EAA25?style=for-the-badge&logo=gnu-bash)](https://www.gnu.org/software/bash/)
  [![Arch](https://img.shields.io/badge/Based_on-Arch_Linux-1793d1?style=for-the-badge&logo=arch-linux)](https://archlinux.org/)

  [Installation Guide](INSTALLATION.md) • [Report a Bug](https://github.com/your-username/Kestrel-Arch/issues) • [Contribute](#contributing)
</div>

---

##  What is Kestrel Arch?

Kestrel Arch is a next-generation deployment engine designed to make installing Arch Linux fast, beautiful, and heavily optimized right out of the box. 

Unlike traditional Electron-based installers, Kestrel's GUI is written entirely in **Rust and Slint**, running natively on Wayland via `cage`. It uses a fraction of the resources while delivering a buttery-smooth, natively compiled graphical experience that interfaces directly with a battle-tested Bash provisioning engine.

---

## ✨ Core Features

### 🏎️ The Hyper-Performance Matrix
Kestrel doesn't just install Arch; it optimizes it. Checking a single box in the GUI enables a suite of system-level enhancements:
* **CachyOS Kernel:** Automatically detects `x86-64-v3` CPUs and deploys the optimized CachyOS kernel.
* **Smart Memory Management:** Pre-configured **ZRAM** (dynamic RAM compression) and **EarlyOOM** to prevent system lockups.
* **I/O & Package Speed:** Enables parallel downloads and optimizes `makepkg` to utilize all CPU cores.
* **Chaotic-AUR Included:** Out-of-the-box access to pre-compiled AUR packages.

### 🌐 Dual-Deployment Architecture
* **Online Mode:** Connect to Wi-Fi natively inside the GUI and pull the absolute bleeding-edge packages directly from Arch mirrors.
* **Offline Mode (Air-gapped):** Deploy a complete working system with zero internet connection in under 3 minutes using Kestrel's compressed offline ISO cache.

### 🎨 17+ Desktop Environments
Whether you want a heavy-duty desktop or a lightweight dynamic tiler, Kestrel handles the dependencies, Display Managers, and Wayland/X11 configurations automatically.
> **Supported:** Hyprland, KDE Plasma, Cosmic, GNOME, Sway, Wayfire, Niri, Qtile, XFCE, Cinnamon, bspwm, and more.

### 💽 Bulletproof Storage Management
* **Wipe Disk:** 1-click automated formatting (Ext4 or BTRFS).
* **Replace Partition:** Safely overwrite an old distro without touching your Windows or data partitions.
* **Advanced Partitioning:** Native `cfdisk` integration right inside the GUI for complex dual-boot setups.

---

## 🚀 Getting Started

Ready to deploy? Download the latest ISO from our [Releases](#) tab and flash it to a USB drive using Rufus, BalenaEtcher, or `dd`.

**Read the full step-by-step setup guide here:**
👉 **[Official Kestrel Arch Installation Guide](INSTALLATION.md)**

### CLI Fallback Mode
Are you deploying to a headless server or prefer the terminal? Kestrel Arch's backend engine (`install.sh`) is fully interactive. You can run the deployment without the GUI directly from the live environment:
```bash
sudo /usr/local/bin/install.sh