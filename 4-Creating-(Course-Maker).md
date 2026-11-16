# Course Maker

Legendary Edition keeps Mari0 AE's Course Maker and adds to it. Courses built here can use the mod's new gameplay systems.

## Editor interface

* **Animated panels.** Panels zoom and fade in over half a second when opened and fade out when closed, with a random motion curve. The tile or enemy you're holding stays visible behind them, fading the other way.
* **Horizontal object scrolling.** When you scroll through objects, the ones next to your selection get smaller the further they are from it.
* **Animated confirmations.** Resetting all settings needs a three-step confirmation.
* **Sliders.** Right-click anywhere on a slider to type a value. Typing into the autoscroll speed uses the real speed, and scroll factor sliders use the factor shown. Sliders push in when pressed, like buttons.
* Changing autoscroll speed or a scroll factor counts as an unsaved change.
* Opening and closing the minimap animates properly.
* GUI elements can't be hovered while panels are closed or animating.
* Tooltip timers reset when the panel view changes.

## Course settings

| Setting | Effect |
|---|---|
| **Skip trans.** | Instant map transitions during play (`disabletransition` in `settings.txt`). Editor transitions still play. |
| **Cont. music** | Continue music between subzones. |
| **No low time** | No hurry music. |
| **No coin cap** | No coin limit. |

### Hidden settings

The editor settings menu also has some hidden options. The game warns you before you use them, because they can change how a mappack plays:

* Camera set to **forward only**
* Turn the **coin limit** off
* **One-time save files** (suspend files)

## Testing

* Quick testing plays only the second half of the invincibility blink.
* Editor transitions stay on while testing, even with **Skip trans.**

## Custom enemies

* Enemies are grouped into categories by their folders. Add `donotcategoriseenemyfolders` to the mappack's settings to turn that off.
* `nocustomenemybg` on a custom enemy hides the red fill behind it in the editor. Handy for enemies that act like built-in entities. `alwaysnocustomenemybg` in [[Nitpicks|5-Settings-(Nitpicks)]] hides it for every custom enemy.
* `displayhiddenenemiesinspawner` in [[Nitpicks|5-Settings-(Nitpicks)]] shows hidden enemy types in the spawner.

See the [[Modding Reference|4-Creating-(Modding-Reference)]] for enemy properties.

## Opening locked mappacks

Hold **LCtrl+LShift** while opening the editor to edit a mappack marked `nofunallowed`.

## Editor nitpicks

`assistmode`, `playmusicineditor`, `disabletooltips`, `pipesineditor`, `noexitconfirmation`, `persistenteditortools`, `persistenteditortoolslocal`, `noeditorpreviews` and `displayhiddenenemiesinspawner`. See [[Nitpicks|5-Settings-(Nitpicks)]].

## Making a new mappack

The [[Mappack Creator|4-Creating-(Utils)#mappack-creator]] in Utils builds a whole mappack skeleton for you, with every world, course and subzone ready to edit.
