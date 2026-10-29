<div align="center">
<img src="https://raw.githubusercontent.com/Kestrel-Arch/Kestrel-Installer/main/airootfs/gui-src/ui/logo.png" alt="Kestrel Arch Logo" width="130" />
​<h1>Kestrel Arch Deployment & Recovery Engine</h1>
​<p><strong>Arch Linux. Memory-Safe. Hardware-Aware. Deployed in Under 3 Minutes.</strong></p>
​<!-- PRIMARY ARCHITECTURE & LANGUAGE SVG BADGES -->
<p>
<a href="https://www.rust-lang.org/"><img src="https://img.shields.io/badge/Core_Engine-100%25_Native_Rust-dea584?style=for-the-badge&logo=rust&logoColor=white" alt="Rust Engine" /></a>
<a href="https://slint.dev/"><img src="https://img.shields.io/badge/Frontend-Slint_1.7.2_UI-06B6D4?style=for-the-badge&logo=slint&logoColor=white" alt="Slint GUI" /></a>
<a href="https://wayland.freedesktop.org/"><img src="https://img.shields.io/badge/Compositor-Cage_Wayland-FFBC00?style=for-the-badge&logo=wayland&logoColor=black" alt="Wayland Kiosk" /></a>
<a href="https://archlinux.org/"><img src="https://img.shields.io/badge/Base-Arch_Linux_Rolling-1793d1?style=for-the-badge&logo=arch-linux&logoColor=white" alt="Arch Linux" /></a>
</p>
​<!-- KERNEL, SCHEDULER & REPOSITORY SVG BADGES -->
<p>
<a href="https://cachyos.org/"><img src="https://img.shields.io/badge/Kernel-CachyOS_BORE_%2F_Mainline-10B981?style=for-the-badge&logo=linux&logoColor=white" alt="Kernel" /></a>
<a href="https://github.com/sched-ext/scx"><img src="https://img.shields.io/badge/Schedulers-sched__ext_(scx)-8B5CF6?style=for-the-badge&logo=linux&logoColor=white" alt="Schedulers" /></a>
<a href="https://aur.chaotic.cx/"><img src="https://img.shields.io/badge/Repository-Chaotic--AUR_Preconfigured-EF4444?style=for-the-badge&logo=arch-linux&logoColor=white" alt="Chaotic AUR" /></a>
<a href="https://dioxuslabs.com/"><img src="https://img.shields.io/badge/Web_Portal-Dioxus_WASM-00B4D8?style=for-the-badge&logo=webassembly&logoColor=white" alt="Web UI" /></a>
</p>
​<!-- CI/CD, HOSTING & SECURITY SVG BADGES -->
<p>
<a href="https://github.com/Kestrel-Arch/Kestrel-Installer/actions"><img src="https://img.shields.io/github/actions/workflow/status/Kestrel-Arch/Kestrel-Installer/build.yml?branch=main&style=for-the-badge&label=Offline%20ISO%20CI&logo=githubactions&logoColor=white" alt="Offline ISO CI" /></a>
<a href="https://github.com/Kestrel-Arch/Kestrel-Installer/actions"><img src="https://img.shields.io/github/actions/workflow/status/Kestrel-Arch/Kestrel-Installer/build-online.yml?branch=main&style=for-the-badge&label=Online%20ISO%20CI&logo=githubactions&logoColor=white" alt="Online ISO CI" /></a>
<a href="https://huggingface.co/"><img src="https://img.shields.io/badge/CDN-Hugging_Face_Datasets-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face CDN" /></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/License-AGPL_v3-3B82F6?style=for-the-badge&logo=gnu&logoColor=white" alt="License" /></a>
</p>
​<br />
​<p>
<a href="#overview"><img src="https://api.iconify.design/lucide/layers.svg?color=%2306b6d4" width="16" height="16" align="absmiddle" /> <strong>Overview</strong></a>  • 
<a href="#system-architecture--execution-pipeline"><img src="https://api.iconify.design/lucide/cpu.svg?color=%2306b6d4" width="16" height="16" align="absmiddle" /> <strong>Architecture</strong></a>  • 
<a href="#core-engine-capabilities-enginers"><img src="https://api.iconify.design/lucide/zap.svg?color=%2306b6d4" width="16" height="16" align="absmiddle" /> <strong>Core Rust Engine</strong></a>  • 
<a href="#the-complete-software--workspace-matrix"><img src="https://api.iconify.design/lucide/layout-grid.svg?color=%2306b6d4" width="16" height="16" align="absmiddle" /> <strong>Software Matrix</strong></a>  • 
<a href="#legacy-hardware-revival--optimization-matrix"><img src="https://api.iconify.design/lucide/shield-check.svg?color=%2306b6d4" width="16" height="16" align="absmiddle" /> <strong>Legacy Revival</strong></a>  • 
<a href="#in-place-recovery--self-healing-alpm-guard"><img src="https://api.iconify.design/lucide/activity.svg?color=%2306b6d4" width="16" height="16" align="absmiddle" /> <strong>Self-Healing & Recovery</strong></a>  • 
<a href="#deployment--cli-operations"><img src="https://api.iconify.design/lucide/terminal.svg?color=%2306b6d4" width="16" height="16" align="absmiddle" /> <strong>Deployment Guide</strong></a>
</p>
</div>
​<img src="https://api.iconify.design/lucide/layers.svg?color=%2306b6d4" width="24" height="24" align="absmiddle" /> Overview
​Kestrel Arch is an automated, hardware-aware Arch Linux provisioning platform and in-place rescue engine. Unlike traditional Electron-based installers (which consume hundreds of megabytes of RAM) or brittle linear Bash scripts (which fail silently when upstream CLI output formats change), Kestrel Arch is engineered from the ground up in memory-safe Rust (engine.rs, main.rs, and kestrel-doctor.rs) paired with a hardware-accelerated Slint 1.7.2 GUI running natively on Wayland via the cage kiosk compositor.
​It scales dynamically from bleeding-edge x86-64-v4 (AVX-512) and x86-64-v3 (AVX2) workstations all the way down to 2010-era Legacy BIOS and early UEFI laptops (such as the Lenovo G560 / G560e and Dell Inspiron 15R 5537) with as little as 2 GB of RAM.
​<img src="https://api.iconify.design/lucide/git-compare.svg?color=%2314b8a6" width="20" height="20" align="absmiddle" /> Architectural Comparison Matrix