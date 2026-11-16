# Snake Slither Scramble

> *Steer the snake block, eat mushrooms to grow, and try to fill every empty tile.*

## How it plays

* The snake uses the snake block graphics.
* It only turns when it crosses a tile. It remembers up to two queued turns and ignores presses in the same or opposite direction.
* Crashing plays a block-hit sound and bumps the head into whatever it hit, then the game ends.
* Fill every empty tile to win. Losing with more than 100 points still counts as a victory.
* Scores of 100 or more earn a title, scaled to the highest possible score.

## Pickups

| Pickup | Appears | Effect |
|---|---|---|
| Mushroom | Always one on screen | +1 point and one segment longer |
| ? block | Every 5 to 10 seconds | +2, +3, +5 or +10 points |
| Starman | Every 15 to 25 seconds | Invincible for 12 seconds (`mariostarduration`) with star music. Pass through walls and yourself. The HUD shows the time left. |

After a Starman wears off, crashes only count again once the head is back on an empty tile.

## Settings

| Setting | Effect |
|---|---|
| **Wall Mode** | The screen edges become walls. |
| **Slow Mode** | The snake moves at the snake block's real speed and uses the green snake block graphic. |

## Nitpicks

* `invinciblesnake`: the snake behaves as if it always has a Starman, without flashing or a timer. Starmen still work.
* `probabilitypasser`: the ? block and Starman appear as soon as there isn't one on screen. Still only one of each, and no Starman while you're invincible.
