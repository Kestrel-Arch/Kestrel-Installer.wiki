# Kestrel Arch: Deployment Documentation

### Welcome to the official deployment guide for Kestrel Arch.

Kestrel is an automated, air-gapped deployment engine designed to bring the control of Arch Linux to a predictable, streamlined, and stylized installation process. Whether deploying to a single workstation or scaling across an infrastructure, this guide covers the entire procedure.
System Requirements

Before deploying Kestrel Arch, ensure your target hardware meets the following minimum specifications:

    Architecture: x86_64

    Firmware: UEFI or Legacy BIOS

    RAM: 4GB Minimum (8GB+ Recommended for Hyper-Performance Matrix)

    Storage: 30GB Minimum (NVMe or SSD highly recommended)

    Graphics: Intel, AMD, or NVIDIA (Nvidia proprietary drivers are cached in the ISO)

    Network: Not required for Offline Deployment.

### Phase 1: Acquiring the Deployment Image

Kestrel Arch is built continuously via an automated pipeline.

    Navigate to the Actions tab in the Kestrel Arch GitHub repository.

    Select the latest successful Build Kestrel Arch ISO workflow run.

    Scroll to the bottom and download the Kestrel-Arch-ISO artifact.

    Extract the .zip file to reveal your .iso image.

### Phase 2: Creating Bootable Media

We highly recommend using Ventoy to boot the Kestrel Arch ISO, though standard flashing tools are also supported.

    The Ventoy Method (Recommended):

        Install Ventoy onto your USB drive.

        Drag and drop the Kestrel Arch .iso file directly onto the Ventoy partition.

    The Flash Method:

        Use Rufus (Windows) or BalenaEtcher (Mac/Linux).

        Flash the .iso to your USB drive. (Note: Rufus users should select "DD Image Mode" if prompted).

### Phase 3: The Deployment Engine (GUI)

Boot your machine from the USB drive. Ensure Secure Boot is disabled in your BIOS/UEFI settings.

Kestrel Arch utilizes a custom Wayland-composited GUI (built in Rust and Slint) to manage the installation. The installer is fully hardware-accelerated and includes automatic software-rendering fallbacks for Virtual Machines and specific NVIDIA GPU states to guarantee stability.

### Step 1: System Configuration

    Target Drive: Select your physical disk from the dropdown (e.g., /dev/nvme0n1 or /dev/sda).

    Installation Mode: * Offline (Fast, Local Cache): Installs instantly using the on-board package cache. (Recommended)

        Online: Downloads the absolute latest packages directly from Arch mirrors.

    Partitioning Strategy: Select how Kestrel should handle your disk.

        HARD NUKE: Completely wipes the drive. Data will be destroyed.

        SAFE MULTI-BOOT / WINDOWS RESIZE: Designed to preserve and coexist with existing operating systems.

### Step 2: User Credentials

Define the parameters for your primary user account and system identification.

    Set your System Hostname (e.g., kestrel-workstation).

    Set your Username and Password.

    Note: If you leave the Root Password blank, it will securely mirror your User Password.

### Step 3: Environment Setup

Customize the software stack that will be deployed to your machine. All options here are natively supported and pre-cached.

    Default Browser: Choose your preferred web engine (Zen Browser is strictly recommended for privacy and performance).

    Desktop Environment: Select from modern Wayland compositors (Hyprland, Cosmic, Niri) or traditional DEs (KDE Plasma, GNOME, XFCE).

    Boot Manager: Choose your bootloader (Limine is recommended for modern deployments, GRUB is available for complex multi-boot scenarios).

    Apply Hyper-Performance Matrix: Toggle this on to automatically configure ZRAM, Fast I/O schedulers (scx-scheds), and kernel-level performance tweaks via linux-cachyos.

### Step 4: Initialization & Monitoring

Review the warning prompt. Once you click Initialize Protocol, the engine will begin writing to the disk.

    Live Progress: A visual bar will track the partitioning, pacstrap, and bootloader stages.

    Deployment Logs: To monitor the raw backend processes, click "View Deployment Logs" to reveal the live console output.

### Phase 4: Post-Installation

Once the deployment hits 100%, you will see the DEPLOYMENT SUCCESSFUL screen.

    Safely remove your USB installation media.

    Hard reboot your machine.

    You will be greeted by your chosen Boot Manager followed by the Display Manager (SDDM) to log into your newly minted Kestrel Arch system.

## Troubleshooting & Faults

If the deployment halts unexpectedly, the engine will trigger a System Fault Detected modal.

   Acknowledge the modal to close it.

   Click View Deployment Logs on the progress screen.

   Scroll to the bottom of the terminal output to identify the exact bash command that failed (e.g., a locked partition, a missing mirror, or an I/O error).

   You can also click Explore Use Cases on the main menu to drop into a live root terminal for manual debugging.