# Nitpicks

Nitpicks are optional settings that live in `alesans_entities/nitpicks.json` in your save folder. They turn on features that would change the classic feel, or that are mainly for debugging, so they're off unless you ask for them.

## Making the file

Go to **Options → Misc** and press **Generate Nitpicks File**. It writes every known key to `alesans_entities/nitpicks.json`. If the file already exists, it adds any keys that are missing and leaves your values alone, so press it again after updating the game to pick up new nitpicks.

## How values work

* Most nitpicks are booleans. Set them to `true` to turn them on.
* A key that's missing counts as off (`nil`).
* `persistenteditortools` is the exception: it's **on** whenever the file exists, and only an explicit `false` turns it off.
* `letterbox` applies whenever the key exists, including when it's `false`.
* `dpifix` takes `true` (scale factor 2) or a number (that scale factor).
* `debugGraphs` uses that exact capitalisation.

Example:

```json
{
    "splitscreenmultiplayer": true,
    "modernmultiplayercamera": true,
    "camerasmoothing": true,
    "modernsizechangeanimation": true,
    "skipintro": true
}
```

Restart the game after editing the file.

---

## Gameplay and physics

| Key | What it does |
|---|---|
| `noportalgun` | Starts you as the classic player type, with no portal gun. |
| `mariomakergravity` | Uses the Super Mario Bros. maximum fall speed. |
| `smwwaterphysics` | Super Mario World swimming. Hold Down to halve each stroke, or Up to make it 50% stronger. Frog Mario isn't affected. |
| `consistentvinespeed` | Climbing down vines is as fast as climbing up. |
| `noairspeedcap` | Holding run in the air speeds you up to full running speed, even if you jumped slower than walking speed (like Super Mario Maker 2). |
| `inertiaphysics` | Jumping or falling off something moving keeps its speed, so you fly off the way it was going. See [Gameplay Changes](2-Playing-(Gameplay-Changes)#inertia-physics). |
| `infinitefireballs` | No limit on active fireballs, hammers, superballs, iceballs, boomerangs or custom power-up projectiles. Bots in Rival Rumble Royale follow it too. |
| `firebuttoncannonhelmet` | The cannon helmet fires with the fire button instead of on its own. |
| `usebuttoncappy` | Throw Cappy with the use button instead of run. |
| `modernsizechangeanimation` | Super Mario Maker 2 style power-up and power-down animations. See [Gameplay Changes](2-Playing-(Gameplay-Changes)#modern-size-change-animation). |
| `dontfreezeonsizechange` | Only the player changing size freezes, like SMBX2. Everything else keeps moving. See [Gameplay Changes](2-Playing-(Gameplay-Changes)#dont-freeze-on-size-change). |

## Lives and time

| Key | What it does |
|---|---|
| `alwaysinfinitetime` | Infinite time from the start. In Boo Baffler Bash the timer never goes down. |
| `alwaysinfinitelives` | Infinite lives from the start. In Jumping Juggle Jamboree touching the ground doesn't end the run. In Block Beat Bonanza reviving is always available and free. |
| `infinitelivesmultiplayer` | Infinite lives in local multiplayer with more than one player. |
| `hurrymode` | Plays the low-time music cue when the timer hits its threshold. |
| `hurrymodeskipfanfare` | Skips the low-time sound and goes straight to fast music at 99. Needs `hurrymode`. |

## Camera and multiplayer

| Key | What it does |
|---|---|
| `splitscreenmultiplayer` | Real splitscreen for local multiplayer. |
| `horizontalsplitscreenviewports` | Two-player splitscreen stacks top and bottom instead of side by side, for a wider view. |
| `centercamera` | Picks the centred camera mode when loading a mappack (outside the editor). |
| `completelycenteredcamera` | Keeps the camera rigidly centred on the furthest player. |
| `modernmultiplayercamera` | Centres on the average position of all players, falls back to the furthest player if everyone's off screen, and moves smoothly. |
| `camerasmoothing` | The camera eases towards where it's going, so it trails slightly behind. |
| `backwardsmoothing` | The camera leads ahead by the amount `camerasmoothing` would make it trail. Needs `camerasmoothing`. |
| `customportalcolors` | Uses your configured portal colours in single player. |
| `noonlinemultiplayernames` | Hides names in online multiplayer. |

More on these in [Camera and Splitscreen](2-Playing-(Camera-and-Splitscreen)).

## Minigames

| Key | What it does |
|---|---|
| `orderedmovementtypes` | Boo Baffler Bash goes through movement types in order (Shy first, then looping) and never uses Super Random. |
| `immortalcombometer` | Boo Baffler Bash's bonus meter always stays full, so every find wins back 5 seconds. |
| `invinciblesnake` | The snake in Snake Slither Scramble can't crash. It doesn't flash or show a timer. |
| `probabilitypasser` | In Snake Slither Scramble, the ? block and Starman appear as soon as there isn't one on screen. |
| `multiplejumping` | In Jumping Juggle Jamboree, every jump is full height, even in mid-air, and landing adds a point and bounces you back up. |
| `removecooldowns` | Rival Rumble Royale's ? blocks have no cooldown. |
| `classicspeedupfastmusic` | In Rival Rumble Royale, a song with no fast version just plays 1.25x faster (and higher) instead of being time-stretched. |

## Display and presentation

| Key | What it does |
|---|---|
| `skipintro` | Skips the intro and goes straight to the main menu. |
| `disabletransitions` | Skips fade and vignette transitions everywhere. |
| `dropshadow` / `forcedropshadow` | Forces drop shadows in loaded mappacks outside the editor. Both names do the same thing. |
| `alwaysnocustomenemybg` | Removes the red fill behind every custom enemy. |
| `slowbackgrounds` | Draws custom backgrounds as repeated tiles instead of the static-background shortcut. |
| `render3d` | 3D rendering. |
| `letterbox` | Sets letterboxing in fullscreen to whatever value you give it. |
| `dpifix` | Scales the window size for high-DPI screens. `true` means 2x, or give a number. |
| `nomusic` | No music. |
| `showtime` | Shows the device's local time. Toggle with **F7**. |
| `showbattery` | Shows battery status, when available. Toggle with **F8**. |
| `showplayercoords` | Shows each visible player's coordinates. Toggle with **F9**. |
| `showfps` | Shows the FPS counter. Toggle with **F11**. |

## Menus and input

| Key | What it does |
|---|---|
| `disablemouseinmainmenu` | Moving the mouse doesn't change the main menu selection. Keyboard and controller still work. |
| `dontpauseonunfocus` | The game keeps running when another window takes focus. |

## Course Maker

| Key | What it does |
|---|---|
| `assistmode` | Sets the editor's starting Assist Mode value, if it hasn't been set already. |
| `playmusicineditor` | Plays music in the editor. |
| `disabletooltips` | No editor tooltips. |
| `pipesineditor` | Loads pipe entities while editing. |
| `noexitconfirmation` | Skips the editor's exit confirmation. |
| `persistenteditortools` | On by default. Set to `false` to stop editor tool settings carrying over between editor actions. |
| `persistenteditortoolslocal` | Saves editor tool settings to the current mappack's `editorsave.json`. |
| `noeditorpreviews` | Hides mappack preview images (the mappack's `editor` folder) in the editor. |
| `displayhiddenenemiesinspawner` | Shows hidden enemy types in the enemy spawner. Use with care. |

## Debugging

| Key | What it does |
|---|---|
| `viewhitboxes` | Draws hitboxes. Toggle with **F10**. |
| `viewanimationnumbers` | Shows animation numbers. Toggle with **LCtrl+0**. |
| `debugGraphs` | Shows FPS, memory, performance and draw graphs. |
| `console` | Opens the LÖVE console. |
| `nologdumping` | Turns off automatic log dumps. You can still force one with **LCtrl+LShift+L**. |

## Android

| Key | What it does |
|---|---|
| `pcversion` | Turns Android mode off and enables Android-safe settings. |
| `hideandroidbuttons` | Hides the on-screen buttons. |
| `androidversion` | When set, uses that value as the Android mode, turns on Android testing mode and updates the display scale. |

## Removed

`FamilyFriendly` and `fourbythree` from Mari0 AE no longer do anything.
