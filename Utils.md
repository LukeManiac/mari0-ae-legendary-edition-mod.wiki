# Utils

*Added in v1.2.0.*

**Utils** sits on the title screen under **Options**. It opens a hub with three tools:

* [Character Formatter](#character-formatter)
* [Font Renderer](#font-renderer)
* [Mappack Creator](#mappack-creator)

## Using the hub

* Move with **Up/Down** (or **W/S**) and pick with **Enter** or **Space**, or use the mouse. The bottom of the hub explains the selected tool.
* **Escape** goes back a page. From the hub, it returns to the title screen with Utils still selected. If a dropdown is open, Escape closes that first.
* Every tool page has a **Back** button in the bottom right.
* Tools work in the background a bit each frame, so the game never freezes. Progress bars show how far along they are. While a tool is busy, Back and Escape wait and tell you so.
* While Utils is open it takes every click and key press. The F-keys and **Alt+Enter** still reach the game.
* If something breaks, the panel shows the error instead of crashing. It's also saved to `alesans_entities/crashes/utils_error.txt`. Press Escape or Enter to go back.
* All of Utils is translated into every language the game has.

---

## Character Formatter

Splits a character's sprite sheets into the colour layers the game uses for recolourable characters.

1. Pick a character from the dropdown. It lists every folder in `alesans_entities/characters` that has a `config.json`.
2. Check the page. It shows the swatches from the `colors` list in `config.json` and every sheet it'll split. A sheet is any `.png` whose name ends in `animations`, like `animations.png` or `biganimations.png`.
3. Press **Format**. It copies the character to `<name>_formatted` and splits each sheet there:
   * Fully opaque pixels matching colour **N** go into layer N (`animations1.png`, `animations2.png`...), drawn in white.
   * Everything else goes into layer 0 (`animations0.png`) in its own colours.
4. Restart the game to play as the formatted character.

Notes:

* Layers you've already made by hand are kept and never overwritten.
* The page tells you how many layers it wrote.
* **Open Folder** opens `alesans_entities/characters`.
* **Format** is disabled if the character has no colours or no sheets. A missing `colors` list, or a colour that isn't three numbers, shows up in red.

---

## Font Renderer

Renders text in the current mappack's font to a `.png`, for thumbnails, title cards and so on. The font in use is shown top right.

### Typing

* The text box shows 6 lines, holds up to 2,000 characters and scrolls both ways. **Enter** adds a line.
* Arrow keys, **Home**, **End**, **Backspace**, **Delete**, the mouse wheel and clicking all work as you'd expect.
* **Ctrl+V** pastes. **Ctrl+C** copies all the text. **Ctrl+X** cuts all of it.
* Characters the font doesn't have show as a red `?`, so you know they won't render.

### Options

| Option | Effect |
|---|---|
| **All caps** | Draws text the way the game does with its capitals font. On by default. |
| **Outline** | Adds the font's black outline. |
| **Align** | Left, centre or right, for lines of different lengths. |
| **Red / Green / Blue** sliders | Text colour, with a swatch. They start on the mappack's HUD colour. |
| **HUD Colour** | Resets the colour and outline to the mappack's HUD settings. |

The preview updates as you type, on the game's sky colour, with its size in pixels.

### Exporting

* **Save PNG** saves to `renders/text <date> <time>.png` in the save folder.
* **Copy Image** puts the render on the clipboard, with transparency where the system supports it. It uses PowerShell on Windows, `osascript` on macOS and `xclip` on Linux. If that fails, it saves to `renders/clipboard.png` and tells you.

---

## Mappack Creator

Creates a new mappack filled with blank courses and subzones. Its options and project files match the standalone Python Mappack Creator, so projects work in both.

There are six tabs: **General**, **Worlds**, **HUD**, **Text**, **Course** and **Create**. Click one, or use **Left/Right** (or **A/D**) when you're not typing.

### General

| Field | Limits |
|---|---|
| **Name** | The folder name |
| **Display name** | Up to 17 characters |
| **Author** | Up to 13 characters |
| **Description** | Up to 51 characters, over three lines |
| **Lives** | 0 to 9999. 0 means infinite. |
| **Physics** | Mari0, SMB, Mari0-SMB2J, SMB2J, Mari0-Maker, Mario Maker or Portal |
| **Camera** | Default, Centered or Forward Only |
| **Icon** | Drop an image onto the window. Right-click the frame or press **Clear** to remove it. |

Number fields use steppers: hold an arrow to keep counting, or click the number to type.

### Worlds

* Checkboxes for **Drop shadow** (warns that it costs performance), **Real time**, **Continue subzone music**, **No hurry music** and **No coin limit**.
* Sliders for **World count** (1 to 999), **Courses per world** (1 to 99) and **Subzones per course** (1 to 13). **Do not create subzones** hides the last one.
* The total number of files is shown at the bottom, turning from grey to orange to dark red as it grows.

### HUD

* **Player name**, or **Use character name for player name**.
* **HUD colour**, from 14 colours.
* **Use letters for worlds above 9**, **Visible HUD**, **Outlined HUD**, **Simple HUD** (always uses the character's name) and **Allow cheats**.
* **Hide HUD collectables**, with a checkbox for each of the 10.

### Text

The two ending lines and their colour, Toad's three lines and Peach's five lines.

### Course

Defaults for every new course:

* **Time limit**: 0 to 9999 in steps of 10. 0 means infinite.
* **Portal gun**: Normal, None, 1 Only, 2 Only or Gel.
* **Background** and **foreground scroll factors**: 0 to 9 in steps of 0.1.

### Create

Before anything is made, the creator checks your values and lists problems in red. The **Create** tab turns red too. It won't create a mappack if:

* The name is empty, contains `/ \ : * ? " < > |`, or is already a folder in the mappack folder.
* The display name, author or description is too long, or the display name is empty and the name is over 17 characters.

Big mappacks only get a warning. At 1,000, 10,000, 100,000 and 1,000,000 files it warns it'll take some time, a lot of time, a very long time or a ridiculously long time. The thresholds are `MAPPACKCREATOR_FILEWARNING` and friends at the top of `utilsmenu.lua`.

#### Buttons

| Button | What it does |
|---|---|
| **Create Mappack** | Writes the mappack with a progress bar. If it fails, the half-made folder is removed. |
| **Delete Mappack** | Deletes the mappack with the current name. Click twice within 3 seconds. Only works on mappacks the creator made, in the save folder. |
| **Prevent deletion from the mappack creator** | On by default. Stops **Delete Mappack** working on this mappack later. Mappacks made since the game started can always be deleted. |
| **Save Project** | Saves every setting, including the icon, to `alesans_entities/mappackprojects` as `.mpckproj`, `.json` or `.cfg`. |
| **Load Project** | Loads a project from the dropdown. Dropping a project file on the window also works. |
| **Reset Properties** | Back to defaults. Click twice within 3 seconds. |

Text is lowercased when a project loads, because the game's text boxes don't show capitals properly.

#### What gets created

* `settings.txt`, `text.txt` and `icon.png`
* The folders `animated`, `animations`, `backgrounds`, `custom`, `enemies`, `music` and `sounds`
* A blank 25x15 course for every course and subzone (`1-1.txt`, `1-1_1.txt`...), with sky and two rows of ground
