# 🦅 Kestrel Arch Deployment Engine — Installation Guide

Welcome to the **Kestrel Arch Deployment Engine**. This guide walks you through the graphical installation process, explaining every toggle, partition strategy, and performance option to ensure a flawless deployment.

---

## ⚠️ Prerequisites & Initial Boot

When you boot from the Kestrel Arch Live USB, the system will automatically bypass the command line and launch the graphical Deployment Engine via the `cage` Wayland compositor.

> **CRITICAL:** Ensure **Secure Boot** is disabled in your motherboard's UEFI/BIOS settings before starting the installation, or the Kestrel kernel will not boot.

---

## Step 1: Deployment Mode
The installer offers two distinct deployment paths based on your environment:

* **🌐 Online (Download Latest):** The recommended standard. It connects to the Arch Linux and Chaotic-AUR mirrors to pull the absolute latest packages, kernel, and dependencies in real-time.
* **📦 Offline (Fast, Local Cache):** A 100% air-gapped installation. It uses the pre-packaged offline cache built into the ISO. It is significantly faster but limits your browser choice to Zen Browser and your Desktop Environment choices to Hyprland, KDE Plasma, or XFCE.

---

## Step 2: Network Setup *(Online Mode Only)*
If you select Online mode and an active Ethernet connection is detected, the installer skips this step entirely. 

If you are on Wi-Fi, the engine scans available networks. Select your SSID from the list, enter the password, and click **Connect & Continue**. The system will verify the connection to `archlinux.org` before proceeding.

---

## Step 3: Storage & Partitioning Strategy
Select the physical drive where Kestrel Arch will be installed. Once selected, you must choose a partitioning strategy.

### Option A: Wipe Disk *(Best for Single Boot)*
Destroys all existing data on the selected drive. The engine automatically creates an EFI System Partition (if your motherboard is UEFI) and a Root partition.
* **Best for:** Fresh hardware or dedicating an entire SSD to Kestrel Arch.

### Option B: Replace Partition
Allows you to format one specific partition (e.g., `/dev/sda3`) to install Kestrel Arch while leaving the rest of the drive untouched.
* **Best for:** Replacing an old Linux distro without touching your Windows partition or data drives.

### Option C: Advanced Partition Manager *(Manual Partitioning)*
This opens the native disk layout manager (`cfdisk`), giving you absolute control over your drive's structure.

#### 🛠️ Manual Partitioning Master Guide
When the `cfdisk` window opens, use your arrow keys to navigate. Here is how to structure your drive:

1. **Creating the EFI Boot Partition (UEFI Systems Only):**
   * Select `[ New ]` -> Set size to **512M** or **1G**.
   * Select `[ Type ]` -> Change to **EFI System**.
   * *(Note: If you have a Legacy BIOS motherboard, skip this step).*
2. **Creating the Root (/) Partition:**
   * Select the remaining free space -> `[ New ]` -> Leave size at default.
   * Select `[ Type ]` -> Change to **Linux filesystem**.
3. **Saving Changes:**
   * Select `[ Write ]`, type `yes`, and hit `Enter`.
   * Select `[ Quit ]`.

#### 📁 Assigning Mount Points & Filesystems
After closing `cfdisk`, the GUI will read your new partitions. You must assign them to the correct mount points in the dropdowns:
* **Root Partition:** Assign to the large Linux partition you created.
* **EFI Partition:** Assign to the 512M EFI partition. 

| Filesystem | Why choose it? |
| :--- | :--- |
| **Ext4** | The rock-solid, battle-tested default. Choose this for pure performance, stability, and zero maintenance. |
| **BTRFS** | An advanced copy-on-write filesystem. Choose this if you want to utilize system snapshots (allowing you to roll back the OS). |

---

## ⚡ Single Boot vs. Dual Boot Setup

How you partition depends entirely on whether you are keeping Windows.

| Scenario | Recommended Strategy | Execution Steps | Bootloader to Choose |
| :--- | :--- | :--- | :--- |
| **Single Boot** *(Only Kestrel)* | **Wipe Disk** | Select your drive, choose "Wipe Disk", and let the engine automate the formatting. | Any (GRUB, systemd-boot, Limine, rEFInd) |
| **Dual Boot** *(Alongside Windows)* | **Advanced Partition Manager** | **1.** Shrink your Windows drive beforehand.<br>**2.** In `cfdisk`, create a **NEW** 512M EFI System partition specifically for Arch. *(Do NOT map Kestrel to the existing Windows EFI partition).*<br>**3.** Create your Linux Root partition.<br>**4.** Map the new EFI and Root partitions in the GUI. | **GRUB** *(Crucial: GRUB includes OS-Prober, which will automatically detect your Windows drive and add it to the boot menu).* |

---

## Step 4: User Credentials
Set up your system identity:
* **System Hostname:** The name of your PC on the network (e.g., `kestrel-node`).
* **Username:** Your primary lowercase login name.
* **User Password:** Your daily login and `sudo` password.
* **Root Password:** Leave this blank to mirror your User password, or define a separate, ultra-secure password for raw root shell access.

---

## Step 5: Environment Setup
Customize the software stack that will define your operating system.

### 🧩 The Software Matrix
* **Default Browser:** Choose between Zen Browser *(highly recommended)*, LibreWolf, Firefox, or Brave.
* **Desktop Environment:** Kestrel supports 17 environments. 
  * *For modern, dynamic tiling:* Select **Hyprland** or **Sway**.
  * *For deep customization and familiarity:* Select **KDE Plasma**.
  * *For extreme lightweight performance:* Select **XFCE** or **LXQt**.
* **Boot Manager:**
  * **GRUB:** The safest choice. Required for Dual-Boot setups.
  * **systemd-boot:** Lightning fast, minimal, but requires UEFI.
  * **rEFInd:** A beautiful graphical boot selection screen.
  * **Limine:** A modern, incredibly fast bootloader.

### 🚀 The Hyper-Performance Matrix
Checking the **"Apply Hyper-Performance Matrix"** box injects Kestrel's custom speed optimizations into the system:
* Enables **ZRAM** (compresses RAM dynamically to prevent out-of-memory freezing).
* Enables **EarlyOOM** (kills runaway processes before they lock the system).
* Optimizes **makepkg** to use all CPU cores for significantly faster AUR package compilations.
* Activates **Parallel Downloads** in Pacman for maximum bandwidth utilization.

---

## Step 6: Deployment Execution
Once you click **Initialize Protocol**, the Kestrel Arch engine takes over. You can monitor the real-time Bash deployment log via the console view at the bottom of the screen. 

When the progress bar reaches 100%, select **Reboot Now**. Remove your USB drive, and welcome to Kestrel Arch!