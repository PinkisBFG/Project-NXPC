<h1 align="center">Project NXPC</h1>
<p align="center">
  <strong>Pokémon Scarlet &amp; Violet</strong> &nbsp;·&nbsp; Windows x64 &nbsp;·&nbsp; Vulkan
</p>
<p align="center">
  <a href="https://github.com/PinkisBFG/Project-NXPC/releases"><strong>Download for Windows x64</strong></a> &nbsp;·&nbsp;
  <a href="README.ru.md">Русский</a> &nbsp;·&nbsp;
  <a href="#quick-start">Quick start</a> &nbsp;·&nbsp;
  <a href="#source-code">Source code</a> &nbsp;·&nbsp;
  <a href="https://github.com/PinkisBFG/Project-NXPC/issues/new?body=%3C!--%20Paste%20the%20template%20from%20Settings%20%E2%86%92%20Diagnostics%20here%2C%20or%20fill%20out%20the%20sections%20below.%20Never%20attach%20keys%2C%20firmware%2C%20game%20data%2C%20saves%2C%20raw%20logs%20or%20memory%20dumps.%20--%3E%0A%0A%23%23%23%20Game%20and%20version%0AProject%20NXPC%20version%20%C2%B7%20Scarlet%20%2F%20Violet%20%2F%20launcher%20%C2%B7%20game%20update%20%C2%B7%20mods%0A%0A%23%23%23%20Steps%20to%20reproduce%0A1.%0A%0A%23%23%23%20What%20happened%0A%0A%23%23%23%20Expected%20result%0A%0A%23%23%23%20How%20often%20it%20happens%0A%0A%23%23%23%20Diagnostics%0A%3C!--%20Optional.%20Review%20the%20ZIP%20from%20Settings%20%E2%86%92%20Diagnostics%20%E2%86%92%20Create%20ZIP%20before%20attaching%20it.%20Otherwise%20list%20Windows%20version%2C%20CPU%2C%20GPU%20and%20driver.%20--%3E">Report a bug</a>
</p>

Project NXPC brings **Pokémon Scarlet** and **Pokémon Violet** together in one portable library. Pick a cartridge and one of three save slots. Set up controls and graphics in the launcher and choose mods for each game.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="library-violet.png">
    <img src="library-scarlet.png" width="800" alt="Select Scarlet or Violet in the Project NXPC library">
  </picture>
</p>

## Quick start

**To play, download [Project-NXPC-1.0-Windows-x64.zip][releases]** from the **Assets** section of version 1.0. Python and Qt are included. You’ll need 64-bit Windows, a CPU compatible with the Intel Haswell instruction set and a Vulkan graphics driver. Leave at least 4 GiB of disk space free after installing your content. We recommend 6 GiB or more.

1. Extract the entire ZIP into a new, empty folder you can write to. Run **Project NXPC.exe**.
2. Choose **Get started** and select your game library. Keep the title IDs in filenames so the launcher can match updates and DLC.
3. Select your update and DLC packages, then choose your own keys file and extracted firmware folder. Wait for installation to finish. You can skip mods.
4. Choose a game, check your controls and save slot, then press **Play**.

> **Dynamic FPS** can speed up some in-game actions. If the timing feels off, try the same action with the mod disabled.

## Updating and moving saves

Close the game and launcher. Back up the entire `engine/user` folder from your previous installation. It contains saves, settings, the album, mods and caches.

- **Keep your progress.** Extract the new version into a separate folder. Before the first launch, copy the contents of the old `engine/user` into the new `engine/user`. Check the library and selected slot. Keep your previous installation until you’ve confirmed that your progress is there.
- **Start fresh.** Extract into an empty folder and leave `engine/user` empty. Extracting over an existing installation can retain your old settings.
- **Move a single playthrough.** Use export and import under **Saves**. When moving to another PC, copy your game library separately.

## Inside the launcher

| Saves | Controls |
| :--- | :--- |
| [![Three slots with the first save selected](saves.png)](saves.png) | [![Assigning buttons on a gamepad](controls.png)](controls.png) |
| Copy a save to a spare slot or export a backup before starting over. | Select a button on the controller diagram to remap it, or switch to keyboard and mouse. |
| **Enhancements** | **Diagnostics** |
| [![Graphics preset and distance controls](enhancements.png)](enhancements.png) | [![Statistics, local ZIP export and GitHub Issues](diagnostics.png)](diagnostics.png) |
| Adjust character distance, animation and shadow settings. | Toggle the stats overlay with **F3** and prepare a report after a crash. |

*Screenshots use a sample library and example saves.*

## Diagnostics

Set the initial visibility of the statistics overlay in **Settings → Diagnostics**. Press **F3** in game to toggle it.

If the game freezes or closes unexpectedly, select it in the library and choose **Settings → Diagnostics → Create ZIP** before launching again. Review the log excerpts, hardware details, settings and mod information. [Open a bug report][bug] and describe the steps, what you expected and what happened.

The launcher sends nothing automatically. Attach only a reviewed report. Keep keys, firmware, game data, saves, raw logs and memory dumps private.

## Source code

Open **Assets** for version 1.0 in [Releases][releases]. Use the named project archives below for development. GitHub’s automatic **Source code** downloads contain the files for this page.

| File | Contents |
| --- | --- |
| `Project-NXPC-1.0-Source.zip` | Engine, launcher, build scripts and instructions in `BUILD.md` |
| `Project-NXPC-1.0-Upstream-sources.zip` | Dependency sources, versions and checksums |
| `SHA256SUMS.txt` | SHA-256 checksums for all three archives |

The engine builds on suyu, yuzu, Citra and Eden. The Windows package includes third-party notices in `licenses/`. Optional mods belong to their authors.

Project NXPC is independent of Nintendo, The Pokémon Company and Game Freak. Games, firmware, keys and optional mods are not included. Use only content you have the right to use.

[releases]: https://github.com/PinkisBFG/Project-NXPC/releases
[bug]: https://github.com/PinkisBFG/Project-NXPC/issues/new?body=%3C!--%20Paste%20the%20template%20from%20Settings%20%E2%86%92%20Diagnostics%20here%2C%20or%20fill%20out%20the%20sections%20below.%20Never%20attach%20keys%2C%20firmware%2C%20game%20data%2C%20saves%2C%20raw%20logs%20or%20memory%20dumps.%20--%3E%0A%0A%23%23%23%20Game%20and%20version%0AProject%20NXPC%20version%20%C2%B7%20Scarlet%20%2F%20Violet%20%2F%20launcher%20%C2%B7%20game%20update%20%C2%B7%20mods%0A%0A%23%23%23%20Steps%20to%20reproduce%0A1.%0A%0A%23%23%23%20What%20happened%0A%0A%23%23%23%20Expected%20result%0A%0A%23%23%23%20How%20often%20it%20happens%0A%0A%23%23%23%20Diagnostics%0A%3C!--%20Optional.%20Review%20the%20ZIP%20from%20Settings%20%E2%86%92%20Diagnostics%20%E2%86%92%20Create%20ZIP%20before%20attaching%20it.%20Otherwise%20list%20Windows%20version%2C%20CPU%2C%20GPU%20and%20driver.%20--%3E
