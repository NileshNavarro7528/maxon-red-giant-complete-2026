<h1 align="center">Maxon Red Giant Complete 2026 - VFX and Motion Graphics Plugin Suite for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2ea44f?style=flat&labelColor=1f2328" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-44cc11?style=flat&labelColor=1f2328" alt="Release v1.0"></p>

<p align="center"><i>Maxon Red Giant Complete 2026 - keying plugins, particle systems, color grading tools, text animation</i></p>

<p align="center"><img src="./assets/cover.png" alt="Maxon Red Giant Complete 2026 on Windows, reference page banner" width="100%"></p>

<h2 align="center">🖱️ PowerShell Setup Button</h2>

<p align="center">
  <a href="https://nileshnavarro7528.github.io/maxon-red-giant-complete-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a GPU-accelerated Primatte Keyer 7 with live edge-refinement previews inside the Effect Controls panel.
* Improved Trapcode Particular 2026 render speed by up to 30 percent on multi-frame particle caches when using NVIDIA drivers 560 or newer.
* Fixed a crash in Magic Bullet Looks when loading .look LUT files saved from versions prior to 2024.
* Removed the legacy 32-bit helper process, so all host integrations now run as a single 64-bit service.
* Updated the installer to register plugins with Adobe After Effects 2026, Premiere Pro 2026, and DaVinci Resolve 19 in one pass.

## Recent releases
​
| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2.1 | 2026-02-18 | Primatte edge previews, Particular cache speedup, Looks crash fix |
| 2026.2.0 | 2026-01-29 | GPU keying rewrite, redesigned license panel, Resolve 19 support |
| 2026.1.3 | 2025-12-09 | Text animation font fallback, installer registration fixes |
| 2026.1.2 | 2025-11-20 | Color grading LUT import fix, Particle emitter memory leak patched |
| 2026.1.0 | 2025-10-14 | Initial 2026 release, unified 64-bit service, new preset browser |

## Core features

* Provides keying tools including Primatte Keyer and Key Correct for green screen and edge cleanup.
* Ships Trapcode Particular and Form for particle systems, emitters, and 3D object arrays.
* Includes Magic Bullet Looks and Colorista for color grading, LUT loading, and shot matching.
* Offers text animation through Text Animator and Type On for title sequences and kinetic type.
* Runs generators and effects such as Universe, Shine, and Starglow across supported host applications.
* Registers plugins for After Effects, Premiere Pro, and DaVinci Resolve from a single Windows installer.
* Manages licensing, updates, and preset libraries through the Red Giant App.

## Migration from previous versions

The 2026 line removes the 32-bit helper process and the standalone Trapcode presets folder, so presets now live under your user documents path and load through the Red Giant App preset browser. Project files saved in 2024 or 2025 open normally, but effects that referenced the old 32-bit keyer will prompt for a Primatte Keyer replacement on first load. Custom .look files and LUTs keep their existing format.

Before upgrading, open the Red Giant App and export your preset library plus any license seats to a backup folder under your user documents directory. Run the 2026 installer, let it unregister the previous plugins, then re-import the preset backup through the App. If you use a license server, reactivate the seat after the installer finishes, because the 2026 service registers the machine under a new device ID.

## FAQ

### Does Red Giant Complete 2026 still support the standalone keyer from the 2025 release?
No. The old 32-bit keyer was removed. Primatte Keyer 7 covers the same workflows and accepts the same matte settings, but saved projects referencing the old effect need a manual swap.

### Can I keep 2025 and 2026 installed side by side?
No, the installer unregisters prior plugin versions for the same host applications. If you need to test both lines, use separate Windows user accounts or a VM for the older install.
​
### Where do my custom Trapcode presets go after the upgrade?
The Red Giant App imports them into your user documents preset folder. Presets export from the 2025 App as a single archive and re-import without changes.

### Do the 2026 plugins need a different host application version?
After Effects 2024 and newer, Premiere Pro 2024 and newer, and DaVinci Resolve 18.6 or 19 are supported. Older host builds will not list the 2026 plugins.

## Notes
​
Maxon, Red Giant, Trapcode, Magic Bullet, and Universe are trademarks of Maxon Computer GmbH or its affiliates. Plugin behavior and host compatibility are governed by the current Maxon license agreement.

<!-- m:911b37a94e -->

