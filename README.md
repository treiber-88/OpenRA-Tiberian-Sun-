# OpenRA-Tiberian-Sun-

Tiberian Sun mod for the OpenRA engine (`playtest-20260222`).

## Installing

Download or clone this repository, then:

| System | How to install | How to start |
| --- | --- | --- |
| Windows | Run `Install Tiberian Sun.bat` | `Play Tiberian Sun.bat` |
| Linux (x86_64) | `bash install-linux.sh` | "Tiberian Sun (OpenRA)" in the applications menu, or `~/.local/share/openra-tiberian-sun/tiberian-sun` |
| macOS (Intel or Apple Silicon) | `bash install-macos.sh` | "Tiberian Sun" in `~/Applications` |

The Linux and macOS installers download the official OpenRA `playtest-20260222` engine and copy
`mods/ts` and `mods/ts-content` from this folder next to it. Run the installer again after changing
the mod files to update the installed copy.

On Linux and macOS the game must be started through the launcher the installer creates. The engine
only looks for mods inside its own folder, and the launcher is what points it at this mod.

The first launch offers to download the free game content files.

## Uninstalling

- Linux: delete `~/.local/share/openra-tiberian-sun` and
  `~/.local/share/applications/tiberian-sun-openra.desktop`.
- macOS: delete `~/Library/Application Support/OpenRA Tiberian Sun` and `~/Applications/Tiberian Sun.app`.
