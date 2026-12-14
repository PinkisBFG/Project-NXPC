<p align="center"><img src="nxpc.png" width="72" alt=""></p>
<h1 align="center">Project NXPC</h1>
<p align="center"><strong>Portable Nintendo Switch emulator for Windows x64</strong><br>
1.0 &nbsp;·&nbsp; Vulkan &nbsp;·&nbsp; NVN HLE &nbsp;·&nbsp; GPL-3.0-or-later</p>

<p align="center">
  <a href="https://github.com/PinkisBFG/Project-NXPC/releases"><strong>Download for Windows</strong></a> &nbsp;·&nbsp;
  <a href="GUIDE.md">User guide</a> &nbsp;·&nbsp;
  <a href="OPEN_SOURCE.md">Inside NXPC</a> &nbsp;·&nbsp;
  <a href="README.ru.md">Русский</a>
</p>

Project NXPC pairs a modified **suyu** engine with a launcher designed for PCs with limited memory. It translates supported NVN graphics calls into Vulkan commands and lets you tune the work each frame takes, from the number of characters on screen to the resolution of their shadows.

Version 1.0 focuses on **Pokémon Scarlet** and **Pokémon Violet**. The launcher selects a build for your game and rendering scale. Compatibility with other Switch titles is untested.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="library-violet.png">
    <img src="library-scarlet.png" width="700" alt="Project NXPC cartridge library on Windows with Scarlet and Violet">
  </picture>
</p>

## One library, three saves per game

| [Keep a second playthrough](GUIDE.md#inside-the-launcher) | [Tune a busy scene](GUIDE.md#diagnostics) |
| --- | --- |
| [![Save slots and backup controls](saves.png)](saves.png) | [![Distance, animation and shadow controls](enhancements.png)](enhancements.png) |
| Copy a save to a spare slot or export a backup. Your settings, saves and album travel together in the portable folder. | Change character distance, animation rate or shadows. Toggle statistics with **F3** to compare the same scene. |

[Set up controls](controls.png) · [Move your saves](GUIDE.md#updating-and-moving-saves) · [Prepare a bug report](GUIDE.md#diagnostics)

## System requirements

These are estimates for **1× rendering**. The reference PC ran Violet 3.0.1 with DLC on a Core i7-4790 and Radeon RX 580 2048SP 8 GB. Other models below are estimates. Results vary with the scene, drivers and mods.

| Component | Minimum target | Recommended |
| --- | --- | --- |
| Windows x64 | [Windows 10 version 1809 or later](https://doc.qt.io/qt-6.12/windows.html) | Windows 11 |
| CPU | Core i5-4590 class, Haswell instruction set | Core i7-4790, i7-4770, Xeon E3-1231 v3 or Ryzen 5 2600 class |
| RAM | 8 GB, experimental for Violet | 16 GB or more, especially for Scarlet |
| GPU with Vulkan driver | 4 GB VRAM · RX 560 (16 CU) or GTX 1050 Ti | 4–8 GB VRAM · RX 570, RX 580 2048SP, GTX 1650 SUPER or GTX 1060 6 GB |
| Storage | NTFS hard drive and 4 GiB free for cache | SSD for NXPC and 6 GiB or more free for cache |

> [!WARNING]
> The Windows build targets Haswell, including AVX2, BMI2 and FMA. AMD FX processors cannot run this build. A long Scarlet session on an 8 GB test system exhausted the Windows memory commit limit and restarted the desktop compositor. Use 16 GB or more for Scarlet.

Allow the listed free space **after** installing your content, on the volume holding `engine/user/cache`. Leave additional room for the Windows page file. Dynamic FPS can speed up some actions. Disable the mod if timing feels wrong.

## Get started

[Download the Windows x64 archive](https://github.com/PinkisBFG/Project-NXPC/releases) and follow the [quick start](GUIDE.md#quick-start). Supply your own game files, firmware and keys. These and optional mods are excluded. Use only content you have the right to use.

[Source archives and build instructions](OPEN_SOURCE.md) · [License](LICENSE) · [Report an issue](https://github.com/PinkisBFG/Project-NXPC/issues/new)

Project NXPC is independent of Nintendo, The Pokémon Company and Game Freak.
