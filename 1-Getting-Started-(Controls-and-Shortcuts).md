# Controls and Shortcuts

## Keybinds

Legendary Edition reworks the controls menu so keyboard, mouse and controller can be mixed freely.

* **Four keybind slots per action.** Each slot is its own page, so you can bind a key, a controller button and a stick direction to the same action.
* **Full controller support**, including joystick buttons, hats (D-pads) and axes.
* **Change controls mid-game** from the pause menu. The pause menu's controls popup works the same way as the Options tab.
* **Pause is a normal control now.** Every player can pause with their own binding instead of everyone sharing Escape. It sits in the always-visible list of controls.
* **Per-page mouse owner.** Each keybind page has its own "uses the mouse" checkbox (`mouseowner` for page 1, `mouseowner2` to `mouseowner4` for the others). On a page where the selected player owns the mouse, the **Aim X**, **Aim Y**, **Portal 1** and **Portal 2** binds are hidden.
* Changing controls saves the game straight away.

### Resetting binds

| Keys | In the controls menu |
|---|---|
| **F6** on a selected bind | Player 1: restore that bind's default. Players 2 to 4: copy the same bind from the previous player on this page. |
| **Ctrl+F6** | Reset, clear or copy the whole page for the current player. |

Hold **Ctrl** and the tooltip switches to describe the full-page action. Pressing **F6** with no bind selected just shows a notice.

> Running the original Mari0 AE may strip the 2nd to 4th keybinds from your save. Back it up first.

## Global hotkeys

These work almost anywhere in the game.

| Key | What it does | Related nitpick |
|---|---|---|
| **F7** | Show or hide the current time | `showtime` |
| **F8** | Show or hide battery status | `showbattery` |
| **F9** | Show or hide player coordinates | `showplayercoords` |
| **F10** | Show or hide hitboxes (on Android: hide the on-screen UI) | `viewhitboxes` |
| **F11** | Show or hide the FPS counter | `showfps` |
| **F12** | Lock or release the mouse to the window | |
| **LCtrl+0** | Show or hide animation numbers | `viewanimationnumbers` |
| **LCtrl+LShift+L** | Force a log dump to `alesans_entities/logs` | `nologdumping` turns automatic dumps off |
| **Alt+Enter** | Toggle fullscreen | |

In splitscreen, each player's coordinates only show in their own viewport.

## Menus

* **Konami code** on the title screen, mappack menu or options: **Up, Up, Down, Down, Left, Right, Left, Right, B, A** turns on cheats.
* **LCtrl+LShift** while opening the editor lets you open a mappack marked `nofunallowed`.
* Skin colours and portal hues can be changed with **WASD** as well as the arrow keys. Letting go of the key saves the game.
* Menus, checkboxes, buttons and dropdowns all animate. Every GUI animation takes 0.25 seconds and picks a random motion curve.

## In-game moves

| Input | Result |
|---|---|
| **Down + Run** as Tanooki | Turn into a statue. Let go of Run to turn back. |
| **Jump** (press, don't hold) as Raccoon or Tanooki at P-speed | Take off and flap. Holding jump no longer keeps you rising, just like Super Mario Bros. 3. |
| **Jump** in mid-air while a power-up changes your size | A silent jump as soon as the animation ends |

See [[Gameplay Changes|2-Playing-(Gameplay-Changes)]] for the details.

## Rival Rumble Royale comeback

A knocked-out human player can type this with their own controls to rejoin once per battle:

**Up, Up, Down, Down, Left, Right, Left, Right, Run, Jump**

See [[Rival Rumble Royale|3-Minigames-(Rival-Rumble-Royale)]].
