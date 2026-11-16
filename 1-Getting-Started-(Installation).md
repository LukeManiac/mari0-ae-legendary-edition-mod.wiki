# Installation

## Requirements

| Requirement | Version |
|---|---|
| **Mari0 AE** | v13.2 |
| **LÖVE** | 11.5 or later (only for the `.love` file) |

A clean Mari0 AE v13.2 install is the best base. Both downloads live on the [Releases page](https://github.com/LukeManiac/mari0-ae-legendary-edition-mod/releases).

## Option 1: the .exe (Windows)

Use this if you're on Windows and don't want to install LÖVE.

1. Open the **Releases** page.
2. Download the Legendary Edition `.exe`.
3. Put it **in the same folder as your original [Mari0 AE](https://forum.stabyourself.net/viewtopic.php?t=3636) game**.
4. Double-click it.

> ⚠️ Don't put the `.exe` in your save folder (`C:/Users/<you>/AppData/Roaming/mari0`). It goes next to the Mari0 AE game, not inside AppData.

## Option 2: the .love (Windows, macOS, Linux)

Use this if you already have LÖVE, or you're on macOS or Linux.

1. Install **LÖVE 11.5 or later** from [love2d.org](https://love2d.org/).
2. Download the Legendary Edition `.love` from **Releases**.
3. Run it in any of these ways:
   * Double-click the `.love` file, if your system links `.love` files to LÖVE.
   * Drag it onto the LÖVE executable.
   * Run it from a terminal:

     ```
     love LegendaryEdition.love
     ```

     Swap `LegendaryEdition.love` for the name of the file you downloaded.

## Running from source

The repository is a plain LÖVE project, so you can run it straight from a clone:

```
git clone https://github.com/LukeManiac/mari0-ae-legendary-edition-mod.git
love mari0-ae-legendary-edition-mod
```

The repo also has a `makelove.toml`, so [makelove](https://github.com/pfirsich/makelove) can build Windows, AppImage and macOS packages from it.

## Where your data lives

Legendary Edition uses the same save identity as Mari0 AE (`mari0`), so it shares a save folder with it:

| System | Save folder |
|---|---|
| Windows | `%appdata%/mari0` |
| macOS | `~/Library/Application Support/LOVE/mari0` |
| Linux | `~/.local/share/love/mari0` |

The default mappack folder is `alesans_entities`. Inside it you'll find things like:

| Path | What it is |
|---|---|
| `alesans_entities/nitpicks.json` | Your [[Nitpicks|5-Settings-(Nitpicks)]] |
| `alesans_entities/minigame_data.json` | Minigame highscores |
| `alesans_entities/logs/` | Log dumps |
| `alesans_entities/crashes/` | Crash reports, including `utils_error.txt` |
| `alesans_entities/characters/` | Custom characters |
| `alesans_entities/rivalrumbleroyalemusic/` | [Custom battle music](3-Minigames-(Custom-Battle-Music)) |
| `alesans_entities/mappackprojects/` | Saved [Mappack Creator](4-Creating-(Utils)#mappack-creator) projects |
| `renders/` (save folder root) | PNGs from the [Font Renderer](4-Creating-(Utils)#font-renderer) |

## Back up your keybinds

Legendary Edition gives every action four keybind slots. Your save stays compatible with plain Mari0 AE, but **running the original Mari0 AE can wipe the 2nd, 3rd and 4th keybinds**. Back up your save folder before switching between the two.
