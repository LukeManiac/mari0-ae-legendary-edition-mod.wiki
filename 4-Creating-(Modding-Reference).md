# Modding Reference

A quick reference for mappack makers and modders. For player-facing settings, see [[Nitpicks|5-Settings-(Nitpicks)]].

## Mappack settings (`settings.txt`)

Each setting is its own line in the mappack's `settings.txt`. A line with the setting's name turns it on.

| Line | Effect |
|---|---|
| `disabletransition` | Instant map transitions during gameplay. Shown as **Skip trans.** in the Course Maker. |
| `continuesublevelmusic` | Music carries on between subzones (**Cont. music**). |
| `nolowtime` | No hurry music (**No low time**). |
| `nocoinlimit` | No coin limit (**No coin cap**). |
| `usesuspends` | One-time save files (suspend files). |
| `overridegraphics` | Daily challenges use the mappack's graphics instead of the built-in ones. |
| `overridesounds` | Daily challenges use the mappack's sounds. |
| `overrideassets` | The old setting. Turns on both of the above. |
| `donotcategoriseenemyfolders` | Don't group custom enemies into categories by folder in the editor. |
| `nofunallowed` | Locks the mappack from editing. Hold **LCtrl+LShift** while opening the editor to get in anyway. |

Minigames always use built-in assets, whatever these say.

## Custom enemy properties

New properties for custom enemy JSON files:

### `nocustomenemybg`

```json
"nocustomenemybg": true
```

Hides the red fill rectangle drawn behind the enemy in the editor. Useful for enemies that act like a built-in entity. Only applies to custom enemies.

### `updatewhensizechange`

```json
"updatewhensizechange": true
```

Keeps the enemy updating and moving while the game is frozen for a power-up or a hit.

* Enemies it spawns (`spawnenemy`, `spawnchildren`) and enemies it transforms into inherit it, even if their own JSON doesn't set it. They pass it on too.
* Everything else stays frozen, but these enemies still collide with it, including players.
* With the `dontfreezeonsizechange` nitpick on, nothing freezes anyway, so every enemy keeps updating.

### Camera-relative enemies

Enemies using `xrelativetocamera` and/or `yrelativetocamera` now stick to the camera exactly every frame, graphic and hitbox both, with no lag.

### A note on `customtimer`

Write `customtimer` logic using the game's existing `customtimer` system. Code that brings its own timer functions tends to break against the game's logic. See [[Contributing and AI Policy|6-Project-(Contributing-and-AI-Policy)]].

## Tunables in `variables.lua`

| Variable | Default | What it controls |
|---|---|---|
| `authorname` | `"lukemaniac"` | Name shown in the intro |
| `authorcolour` | `{33, 173, 16}` | Intro text colour (it pulses between this and half of it) |
| `raccoonplanefull` | `1.1` | Seconds at full speed to fill the P-meter |
| `raccoonflaptime` | `0.3` | Length of one raccoon/tanooki flap |
| `mariostarduration` | `12` | Starman length, also used in Snake Slither Scramble |
| `modernsizechangeparttime` | `1/8` | Length of each step of the modern size change animation |
| `modernsizegrowscales` | `{0.75, 0.625, 0.875, 0.75, 1}` | Heights for small-to-big |
| `modernsizeshrinkscales` | `{0.75, 0.875, 0.625, 0.75, 0.5}` | Heights for big-to-small |
| `modernsizesuitparts` | `5` | Steps for big-to-big |
| `camerasmoothingspeed` | `4` | How fast `camerasmoothing` catches up (higher is faster) |
| `flagpolewaittime` | `5` | Seconds the first player on the flagpole waits for others |
| `donutfalltime` | `1` | Seconds a donut block shakes before it falls |
| `donutoffsetspeed` | `8` | Shakes per second for donut blocks and icicles |
| `icicleshakedist` | `5` | Icicles shake when a player below is this many tiles away |
| `iciclefalldist` | `2` | Icicles stop shaking and fall when a player below is this close |
| `icicleshakeangle` | `18` | How far icicles tilt each way while shaking, in degrees |
| `thwomprestwait` | `0.25` | Seconds a Thwomp waits after getting back before it can attack again |
| `chainchompattackwait` | `chainchompattackstart-1` | When a Chain Chomp starts its 1-second wait before lunging |
| `chainchompfreecount` | `49` | Lunges stopped by the chain before a Chain Chomp breaks free |
| `chainchompfreelinkdist` | `6/16` | Spacing of the broken chain's links trailing a free Chain Chomp |

In `minigames.lua`:

| Variable | Default | What it controls |
|---|---|---|
| `victoryscore` | `100` | Losing an endless minigame above this counts as a victory |
| `BOO_FOUND_ANIMS` | table | Boo Baffler Bash found animations. Add entries to add animations. |

In `utilsmenu.lua`, `MAPPACKCREATOR_FILEWARNING` and the constants next to it set when the Mappack Creator warns about size.

## Mappack animations

Animations in a mappack's `animations` folder stop completely while the game is paused or frozen for a size change. Nothing in them runs, waits or counts time.

* Button presses while paused or frozen don't trigger anything, and neither does letting go of them afterwards.
* A button release only triggers if its press did. Holding a button from before the course started and letting go doesn't set off a release.
* Letting go of a button while paused or frozen triggers once the game carries on, as long as the button is still up.
* Landing and getting hurt don't trigger animations while the game is paused or frozen.
* Players can't die while `loadlevel` or `loadlevelinstant` fades the screen out.

## Music file naming

These suffixes work for mappack music, custom battle music and built-in names:

| File | Plays |
|---|---|
| `song.ogg` | The looping song |
| `song-intro.ogg` | Once, before `song.ogg` |
| `song-fast.ogg` | When time runs low |
| `song-fastintro.ogg` or `song-introfast.ogg` | Once, before `song-fast.ogg` |

Mappack music can be `.ogg` or `.mp3`. Fast intros don't show up as separate songs in the editor's music list. More in [[Custom Battle Music|3-Minigames-(Custom-Battle-Music)]].

## Intro jingles

The intro picks a random `.ogg` from anywhere under `sounds/intro/`. Drop more in to add to the pool.

## Minigame graphics

Each minigame's menu graphic is a 192x50 image at `graphics/minigames/<id>.png`.

## Sounds in code

Use the `newsound` function to load sounds. It's the optimised loader the mod uses everywhere.

## Logs and debugging

* Logs dump to `alesans_entities/logs`. Force one with **LCtrl+LShift+L**. Turn auto-dumps off with `nologdumping`.
* Calling `setframe` on a nil quad group logs `Failed to get "<name>" from nil quadgroup.` instead of crashing.
* **F10** shows hitboxes and **LCtrl+0** shows animation numbers, outside the editor too.
