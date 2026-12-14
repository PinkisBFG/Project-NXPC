<h1 align="center">Project NXPC</h1>
<p align="center">
  <strong>Pokémon Scarlet &amp; Violet</strong> &nbsp;·&nbsp; Windows x64 &nbsp;·&nbsp; Vulkan
</p>
<p align="center">
  <a href="README.ru.md">Русский</a> &nbsp;·&nbsp;
  <a href="https://github.com/PinkisBFG/Project-NXPC/releases">Releases</a> &nbsp;·&nbsp;
  <a href="https://github.com/PinkisBFG/Project-NXPC/issues/new?body=%3C!--%20Paste%20the%20template%20from%20Settings%20%E2%86%92%20Diagnostics%20here%2C%20or%20fill%20out%20the%20sections%20below.%20Never%20attach%20keys%2C%20firmware%2C%20game%20data%2C%20saves%2C%20raw%20logs%20or%20memory%20dumps.%20--%3E%0A%0A%23%23%23%20Game%20and%20version%0AProject%20NXPC%20version%20%C2%B7%20Scarlet%20%2F%20Violet%20%2F%20launcher%20%C2%B7%20game%20update%20%C2%B7%20mods%0A%0A%23%23%23%20Steps%20to%20reproduce%0A1.%0A%0A%23%23%23%20What%20happened%0A%0A%23%23%23%20Expected%20result%0A%0A%23%23%23%20How%20often%20it%20happens%0A%0A%23%23%23%20Diagnostics%0A%3C!--%20Optional.%20Review%20the%20ZIP%20from%20Settings%20%E2%86%92%20Diagnostics%20%E2%86%92%20Create%20ZIP%20before%20attaching%20it.%20Otherwise%20list%20Windows%20version%2C%20CPU%2C%20GPU%20and%20driver.%20--%3E">Report a bug</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="library-violet.png">
    <img src="library-scarlet.png" width="800" alt="Select Scarlet or Violet in the Project NXPC library">
  </picture>
</p>

Project NXPC pairs a portable launcher with a modified **suyu** engine for **Pokémon Scarlet** and **Pokémon Violet**. Choose a cartridge, pick one of three save slots and press **Play**. You can keep a second playthrough or try a different mod setup without giving up your main save.

> **Version 1.0 is in testing.** The Windows package and corresponding source are being prepared. The screenshots below use sample library and save data.

## Inside the launcher

| Saves | Controls |
| :--- | :--- |
| [![Three slots with the first save selected](saves.png)](saves.png) | [![Assigning buttons on a gamepad](controls.png)](controls.png) |
| Copy a save to a spare slot or export a backup before starting over. | Select a button on the controller diagram to remap it, or switch to keyboard and mouse. |
| **Enhancements** | **Diagnostics** |
| [![Graphics preset and distance controls](enhancements.png)](enhancements.png) | [![Statistics, local ZIP export and GitHub Issues](diagnostics.png)](diagnostics.png) |
| Adjust character distance, animation and shadow settings. | Toggle the stats overlay with **F3** and prepare a report after a crash. |

## First launch

The Windows build targets **Haswell or newer x64 CPUs** and requires a **Vulkan** graphics driver. Leave at least **4 GiB** free after installing your content. We recommend 6 GiB or more.

1. Extract the entire Windows ZIP to a writable folder and run **Project NXPC.exe**. The package includes Python and Qt.
2. Select **Get started** and choose your library. Keep the title IDs in the filenames so the launcher can match games, updates and DLC.
3. Select your update and DLC packages, then choose your own keys and extracted firmware. Wait for installation to finish.
4. Skip optional mods or choose them separately for each game. Check **Controls** and **Saves** before pressing **Play**.

**Dynamic FPS** can speed up some in-game actions. If the timing feels off, try the same action with the mod disabled.

## Moving to a new PC

Close the game and launcher. Back up the entire `engine/user` folder, which contains your saves, settings, album, mods and cache. For a single playthrough, use **Saves → Export**. Extract a new version into a separate folder so you can keep your previous installation intact.

## Reporting a problem

Select the affected game and open **Settings → Diagnostics → Create ZIP** before the next launch. Review the filtered logs, PC specifications, settings and mod information. Use **Copy template** or [open a bug report][bug]. Explain what you did, what happened and how often it happens.

The launcher sends nothing automatically. Attach only a reviewed report. Keep keys, firmware, game data, saves, raw logs and memory dumps private.

## Credits

The engine builds on suyu, yuzu, Citra and Eden. The Windows package includes third-party notices in `licenses/`. Optional mods belong to their authors.

Project NXPC is independent of Nintendo, The Pokémon Company and Game Freak. Games, firmware, keys and optional mods are not included. Use only content you have the right to use.

[bug]: https://github.com/PinkisBFG/Project-NXPC/issues/new?body=%3C!--%20Paste%20the%20template%20from%20Settings%20%E2%86%92%20Diagnostics%20here%2C%20or%20fill%20out%20the%20sections%20below.%20Never%20attach%20keys%2C%20firmware%2C%20game%20data%2C%20saves%2C%20raw%20logs%20or%20memory%20dumps.%20--%3E%0A%0A%23%23%23%20Game%20and%20version%0AProject%20NXPC%20version%20%C2%B7%20Scarlet%20%2F%20Violet%20%2F%20launcher%20%C2%B7%20game%20update%20%C2%B7%20mods%0A%0A%23%23%23%20Steps%20to%20reproduce%0A1.%0A%0A%23%23%23%20What%20happened%0A%0A%23%23%23%20Expected%20result%0A%0A%23%23%23%20How%20often%20it%20happens%0A%0A%23%23%23%20Diagnostics%0A%3C!--%20Optional.%20Review%20the%20ZIP%20from%20Settings%20%E2%86%92%20Diagnostics%20%E2%86%92%20Create%20ZIP%20before%20attaching%20it.%20Otherwise%20list%20Windows%20version%2C%20CPU%2C%20GPU%20and%20driver.%20--%3E
