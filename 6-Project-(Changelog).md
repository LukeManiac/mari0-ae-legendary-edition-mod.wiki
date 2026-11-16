# Changelog

The newest release is at the top. Each entry links to the page with the full details.

---

## Latest changes

These are listed in the README's "What's New" section and aren't tied to a version number yet.

* **Intro:** shows the author's name (`authorname`) scaling in with a random motion curve, with per-letter pulsing colour from `authorcolour`. A random jingle plays from `sounds/intro`. The intro now always plays to the end of its sound, unless you use the new `skipintro` nitpick. The one-second pre-intro delay is gone.
* Stronger `drift_pull`, `arch`, `tidal`, `dip`, `crest` and `hook` motion curves (they used to look almost linear).
* **F9** / `showplayercoords` toggles player coordinates.
* Hitbox debugging works outside the editor.
* Loading overlays for specific operations.
* Shaders can be changed while playing.
* Better Yoshi walk animation (thanks to WilliamFrog).
* Animation numbers moved to **LCtrl+0** / `viewanimationnumbers`.
* `noeditorpreviews` hides a mappack's `editor` folder previews.
* Removed the obsolete `FamilyFriendly` and `fourbythree` nitpicks.
* Custom pause menu animations.
* Faster sound loading with `newsound`.
* New and improved sounds: intro, key, keyopen, oneup, fireball, raccoonswing, boomerang, freeze, iceball, iceballhit, iceblockbreak, melt, helmet, helmetspike, helmetremove, magic, raccoonplane, dialog, beep, drybonesshell and error.
* Less aggressive vertical camera seeking, so you're less likely to end up off screen.

---

## v1.2.1

### New
* `inertiaphysics` nitpick: jumping or falling off something moving keeps its speed. See [[Gameplay Changes|2-Playing-(Gameplay-Changes)#inertia-physics]].

### Fixed
* Custom backgrounds no longer crash the game when they're drawn. They also stop scrolling sideways at the highest scroll factor, the same as up and down.
* Players can't die while the screen fades out for the next course or an animation's `loadlevel`/`loadlevelinstant`.
* Moving up through a top-only object (moving platform, tracked object, custom `platform` enemy, seesaw or donut) without holding jump no longer sticks you onto its top.
* Standing on a rising custom `platform` enemy shows your skid instead of the running frames.

### Improved
* **Enemies:** donut blocks, icicles, Thwomps, Monty Moles and Chain Chomps all behave more like their Super Mario Maker 2 versions, including Chain Chomps breaking free with their chain trailing behind. See [[Gameplay Changes|2-Playing-(Gameplay-Changes)#enemies]].
* **Mappack animations** pause completely while the game is paused or frozen, and button triggers handle pauses properly. See [[Modding Reference|4-Creating-(Modding-Reference)#mappack-animations]].

---

## v1.2.0

### New
* **[[Utils|4-Creating-(Utils)]]** hub on the title screen under Options, with three tools:
  * **Character Formatter**: splits sprite sheets into colour layers.
  * **Font Renderer**: renders text in the mappack's font to PNG or the clipboard.
  * **Mappack Creator**: builds a full mappack skeleton, with project files compatible with the Python Mappack Creator.
* Title screen items are 12 px apart (was 16) to fit Utils.

### Improved
* **Sliders:** right-click anywhere to type a value, on every slider. Typed values snap to the nearest position, count as a release, and the cursor animates. Tracks are rounded.
* **Course Maker:** typed autoscroll speeds and scroll factors use real values. Changing them marks the course as unsaved.
* **Languages:** Spanish, Esperanto, Portuguese, Russian and Turkish now translate **Cont. music**, **No low time** and **No coin cap**.

---

## v1.1.1

### New
* **[[Rival Rumble Royale|3-Minigames-(Rival-Rumble-Royale)]]**: four-player battle with bots, 25 difficulty levels, generated arenas, sudden death and [[custom music|3-Minigames-(Custom-Battle-Music)]].
* Nitpicks: `removecooldowns`, `classicspeedupfastmusic`, `modernsizechangeanimation`, `dontfreezeonsizechange`, `camerasmoothing`, `backwardsmoothing`, `noairspeedcap`.
* **Modern size change animation** and **don't freeze on size change**. See [[Gameplay Changes|2-Playing-(Gameplay-Changes)]].
* **Camera smoothing.** See [[Camera and Splitscreen|2-Playing-(Camera-and-Splitscreen)]].
* **Multiplayer flagpole** that waits for everyone.
* Custom enemy property `updatewhensizechange`.
* Minigame framework: sliders, checkbox-sliders, file-driven dropdowns, up to 4 players, own physics, custom results screens and jingles, "save highscore?" prompt when quitting. Scores of 0 are never saved.
* Splitscreen: minigames can choose viewports and per-viewport HUD.
* Music: `-intro` and `-fast` work for built-in names. Fast music starts right after the low-time sound. Custom fast music can have its own intro.

### Fixed
* Mouse aim in splitscreen is exact in every viewport.
* Player projectiles in splitscreen last while inside the course.
* Only the thrower can catch their boomerang.
* Tanooki statue colours and invincibility after Star or blinking ends.
* Stomp chain scoring is back to 100, 200, 400... then 1-ups.
* Changing form ends animations the new form lacks, keeps ducking, and keeps the blink timer.
* Finishing a course removes everyone from Lakitu clouds.
* Minigame dropdowns stay in place when the description scrolls.
* Corner clipping next to semisolids.

### Improved
* Pause menu prompts list options vertically.
* Block Beat Bonanza revive prompt matches the pause menu.
* Raccoon and Tanooki: P-speed kept on landing and running, stomps refill it, P-meter cap, full flap animation, and flying on Yoshi.

---

## v1.1.0

### New
* **[[Minigames|3-Minigames]]** tab in the mappack menu with highscores, scrolling descriptions and short big-number units.
* [[Boo Baffler Bash|3-Minigames-(Boo-Baffler-Bash)]], [[Snake Slither Scramble|3-Minigames-(Snake-Slither-Scramble)]], [[Jumping Juggle Jamboree|3-Minigames-(Jumping-Juggle-Jamboree)]] and [[Block Beat Bonanza|3-Minigames-(Block-Beat-Bonanza)]].
* Nitpicks: `orderedmovementtypes`, `invinciblesnake`, `multiplejumping`, `probabilitypasser`, `immortalcombometer`. `alwaysinfinitetime` and `alwaysinfinitelives` now work in minigames.

---

## Initial release

### Highlights
* **Controls:** four keybind slots per action, full controller support, per-page mouse owner, **F6** / **Ctrl+F6** reset and copy, change controls mid-game, per-player pause.
* **Splitscreen** (`splitscreenmultiplayer`, `horizontalsplitscreenviewports`) and new cameras (`completelycenteredcamera`, `modernmultiplayercamera`).
* Super Mario Maker 2 style multiplayer warps.
* 30+ new [[Shaders|2-Playing-(Shaders)]].
* Super Mario Bros. Deluxe audio and daily challenge fanfares.
* New GUI: animated checkboxes, buttons and dropdowns, a real volume slider, dropdown-based misc menu, scaled pause menu and prompts, scene transitions, animated world cursor.
* Editor: animated panels, horizontal object scrolling, three-step reset confirmation, hidden settings (forward-only camera, coin limit, suspend files).
* Luigi's own sprites, Poncho and Aviator hats, Tanooki statue mode.
* Nitpicks: `showtime` (**F7**), `showbattery` (**F8**), `infinitefireballs`, `displayhiddenenemiesinspawner`, plus **Generate Nitpicks File**.
* Mappack setting `disabletransition`, custom enemy `nocustomenemybg`, folder-based enemy categories.
* Log dumping to `alesans_entities/logs`, forced with **LCtrl+LShift+L**.
* Music priority: Mega Mushroom, then Starman, then P-Switch.
* Default mappack folder is `alesans_entities`. Window scale defaults to 4.

### Fixed
* The long-standing crash when drawing scissored objects with shaders on.
* Music stuck on a paused intro after quitting.
* Rising water graphics, screen shake only affecting the HUD, intro text when maximised, DLC download crash.
* Custom power-up issues under Super Mario Maker physics.
* Shoe midair jumps, Sonic block-hit crash, Toad's cape arms, Mario's colourables, ice sounds.
* Saves reported as successful when they weren't.

### Removed
* The `"pipe not found"` spam during character debugging.
* Image files for the dropdown arrow and checkbox (now drawn natively).
