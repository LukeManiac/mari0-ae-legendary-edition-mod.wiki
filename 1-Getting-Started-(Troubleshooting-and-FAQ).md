# Troubleshooting and FAQ

## Installing

**The .exe won't find my stuff / acts like a fresh install.**
Make sure the `.exe` sits next to your Mari0 AE game folder, not inside `AppData/Roaming/mari0`. See [[Installation|1-Getting-Started-(Installation)]].

**Which Mari0 AE version do I need?**
v13.2. A clean install is best.

**Do I need LÖVE?**
Only for the `.love` file. The `.exe` includes it. For the `.love`, use LÖVE 11.5 or later.

## Saves and settings

**My extra keybinds disappeared.**
Running the original Mari0 AE can remove the 2nd to 4th keybinds. Back up your save folder before switching.

**Where's my save folder?**
`%appdata%/mari0` on Windows, `~/Library/Application Support/LOVE/mari0` on macOS, `~/.local/share/love/mari0` on Linux.

**How do I turn on splitscreen / camera smoothing / the modern power-up animation?**
They're [[Nitpicks|5-Settings-(Nitpicks)]]. Press **Generate Nitpicks File** in **Options → Misc**, set the ones you want to `true` in `alesans_entities/nitpicks.json`, and restart.

**I updated and the new nitpicks aren't in my file.**
Press **Generate Nitpicks File** again. It adds missing keys without touching your values.

**`backwardsmoothing` does nothing.**
It needs `camerasmoothing` on as well.

**`hurrymodeskipfanfare` does nothing.**
It needs `hurrymode` on as well.

**Mouse clicks land in the wrong place in fullscreen.**
Check the `letterbox` nitpick. Letterboxing can shift mouse input.

**The intro takes too long.**
Set `skipintro` to `true`.

## Playing

**Raccoon Mario won't fly when I hold jump.**
That's on purpose. Like Super Mario Bros. 3, you tap jump to flap. See [[Gameplay Changes|2-Playing-(Gameplay-Changes)#raccoon-and-tanooki]].

**My friend went into a pipe and now I can't use another one.**
Multiplayer warps work like Super Mario Maker 2. Everyone has to take the same pipe or door to the new map.

**The flag isn't coming down.**
In multiplayer the flagpole waits for everyone, up to 5 seconds. See [[Gameplay Changes|2-Playing-(Gameplay-Changes)#flagpole]].

**Splitscreen looks a bit off at window scale 3.**
Downscaled viewports can look odd at that scale. Try another scale.

## Minigames

**My score wasn't saved.**
Scores of 0 are never saved. If you quit from the pause menu, pick **Yes** at the "save highscore?" prompt.

**My custom battle music isn't showing up.**
Put it in `sounds/rivalrumbleroyalemusic` or `alesans_entities/rivalrumbleroyalemusic`, as `.ogg`. See [[Custom Battle Music|3-Minigames-(Custom-Battle-Music)]].

## Crashes and bug reports

**The game crashed.** Collect these before reporting:

* Logs from `alesans_entities/logs` (force a dump with **LCtrl+LShift+L** if the game's still running)
* Anything in `alesans_entities/crashes`, including `utils_error.txt` if the crash was in [[Utils|4-Creating-(Utils)]]
* What you were doing, which mappack, and your `nitpicks.json`

Then open an issue on the [repository](https://github.com/LukeManiac/mari0-ae-legendary-edition-mod/issues).
