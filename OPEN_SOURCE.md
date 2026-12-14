# Inside Project NXPC 1.0

[Project home](README.md) · [User guide](GUIDE.md) · [Русский](OPEN_SOURCE.ru.md) · [Release files](https://github.com/PinkisBFG/Project-NXPC/releases)

Project NXPC is a Windows fork of suyu with a portable launcher. The launcher knows about games, profiles and saves. A separate C++ process runs the emulation. This separation lets you change a control mapping or inspect a save without starting the game.

## Follow one press of Play

```mermaid
flowchart TD
    L["Collection · Python and PySide6"] --> P["Select game, save slot and render scale"]
    P --> E["Start the matching engine process"]
    E --> J["Dynarmic · ARM64 to x86-64"]
    J --> N["Supported NVN calls"]
    N --> Q["Record and queue graphics commands"]
    Q --> V["Vulkan · draw and present"]
    E <--> S["Portable profile · engine/user"]
    L <--> S
```

1. **Prepare the profile.** The Windows entry point in `tools/portable/start.cpp` starts the packaged Python interpreter and `app/entry.pyw`. In the source archive, look under `launcher/nxpclauncher/`. The launcher selects the executable in `paths.py`, checks the save selection in `launch.py` and merges the preset into `qt-config.ini` through `portable.py` and `tools/nxpc_ini_merge.py`.
2. **Run guest code.** Dynarmic translates blocks of ARM64 instructions into x86-64 code as the game runs. The integration in `nxpc/src/core/arm/dynarmic/arm_dynarmic_64.cpp` can dispatch supported graphics calls to the host directly.
3. **Build a frame.** NVN is the graphics interface the game uses. The high-level emulation layer in `nxpc/src/core/nxpc_nvn_hle.cpp` interprets supported calls. Under `nxpc/src/video_core/`, `nvn_hle/executor.cpp` queues command lists and coordinates the CPU and GPU threads. The `renderer_vulkan/vk_nvn_*` files handle drawing and presentation. This path is tuned for the two supported titles.
4. **Control memory use.** The portable launcher requests a sparse page table. On NTFS, a temporary file in the cache can reserve a large range while allocating disk space as pages are written. See `nxpc/src/common/virtual_buffer.cpp`. If this fails, private memory use can rise sharply. Violet requests the 8 GB profile. Scarlet has a separate new-game path for an empty slot.

| Selection | Executable in `engine/` |
| --- | --- |
| Violet at 1× | `suyu-low-memory.exe` |
| Scarlet at 1× | `suyu-scarlet.exe` |
| Either game at 1.25× | `suyu-scale125.exe` |
| Command-line frontend | `suyu-cmd.exe` |

## What persists

Slot 1 uses the ordinary save tree. Slots 2 and 3 use `nxpc-slots/2` and `nxpc-slots/3` below the save root. The launcher passes `NXPC_SAVE_SLOT` to the process. See `save_slots.py` and `nxpc/src/core/file_sys/savedata_factory.cpp`. Close the launcher and game before copying the entire `engine/user` directory. Slots on one disk are vulnerable to the same disk failure, so export a backup elsewhere.

The **F3** overlay displays live statistics. **Create ZIP** in Diagnostics writes a local `system.json`, a `report.md` template and any available filtered log excerpts. The report can identify your hardware, game version, settings and mods. Read it before attaching it. The launcher does not upload reports. Optional mod checks and downloads use the network.

## Get the source

Use the named assets in [Releases](https://github.com/PinkisBFG/Project-NXPC/releases). GitHub’s automatic archives contain this documentation repository.

| Asset | Start here |
| --- | --- |
| `Project-NXPC-1.0-Source.zip` | Open `NXPC-source/BUILD.md`. The engine is in `nxpc/`, the interface in `launcher/` and the packaging code in `tools/`. |
| `Project-NXPC-1.0-Upstream-sources.zip` | Match dependency archives and build recipes against `NXPC-upstream/sources.json` by SHA-512. |
| `Project-NXPC-1.0-Notices.zip` | Read `NXPC-notices/README.md` for component terms, source provenance, relinking, audio generation and the System-VC packaging script. |

Use PowerShell 7 in a fresh writable source directory. Install the toolchain and Python dependencies listed in `BUILD.md`. The default engine build fetches pinned dependencies and needs no games, keys or private optimization profile.

```powershell
pwsh -NoProfile -File scripts\build-variants.ps1 -Jobs 2
```

The script selects sources from the records in `audit/`, including versions in `recovered/` and `variants/`. It stages each executable in `build/engines`. Edit the selected source and use `-AllowEdits` in a fresh copy for local changes. Keep debugging symbols private.

The optimized Windows engines use profile-guided optimization (PGO). The private execution counts are omitted. An ordinary build uses the same source selections and will produce different binary hashes. Compare functionality separately from frame rates.

## Rights and attribution

The original NXPC engine changes, launcher and project scripts are released under **GPL-3.0-or-later**. You can study, modify and redistribute that code under [the GNU GPL version 3](LICENSE) or any later version. When sharing a modified build, preserve notices, identify and date changes, provide the license and make its corresponding source and build scripts available under the applicable terms.

The engine builds on suyu, yuzu, Citra and Eden. See `nxpc/PROVENANCE.md`, `nxpc/.reuse/dep5` and the file headers. The Windows build uses [FFmpeg](https://ffmpeg.org/legal.html) under LGPL-2.1-or-later. Its sources and build recipe are in the upstream archive. [Qt](https://www.qt.io/development/open-source-lgpl-obligations), PySide6 and Shiboken are shared libraries. Component licenses, artwork credits and third-party notices remain applicable. The GPL grant for the code does not license trademarks, games, keys, firmware or optional mods.
