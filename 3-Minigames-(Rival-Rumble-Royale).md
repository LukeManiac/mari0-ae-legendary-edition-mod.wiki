# Rival Rumble Royale

> *Last one standing wins! Grab power-ups from the ? blocks and knock everyone else out.*

A four-player battle mode inspired by the battle mode of *Super Mario 4 Jugadores*. Every round has four players. Any seat without a human gets a bot.

## Settings

| Setting | Options | Default |
|---|---|---|
| **How many players are human?** | 1 (P2 to P4 are bots), 2, 3, or 4 (no bots) | |
| **Bot difficulty** | 25 levels, from Complete Noob to THE UNDEFEATABLE. Coloured green (weakest) to dark red (strongest). | Skilled |
| **Battle theme** | Overworld, Underground, Castle, Portal, Night Overworld | |
| **Battle music** | Overworld, Underground, Castle, or any [custom song](3-Minigames-(Custom-Battle-Music)) | Overworld |
| **Bot Splitscreen** | On: bots get viewports too, so you can watch them. Off: only humans get one. | On |
| **Starting lives** | 5 to 100 | 10 |
| **Timer** | Checkbox plus a slider from 100 to 1000 seconds, in steps of 10 | Off (300 when ticked) |

Splitscreen is always on here. With a single viewport, it fills the screen. The battle uses the game's own physics, not Super Mario Maker physics.

## Starting a battle

* P1 spawns top left, P2 top right, P3 bottom left, P4 bottom right.
* A countdown shows **3**, **2**, **1**, then **go!**. Nobody can move and no music plays until **go!**.

## Arenas

Each battle generates a fresh arena, 40 tiles wide and 30 high, with the camera scrolling vertically. The two halves mirror each other, so it's fair.

| Theme | Features |
|---|---|
| Overworld | Pipes, hills, bushes, trees and clouds |
| Night Overworld | The Overworld with a grey palette and a black sky |
| Underground | Brick ceiling and pipes |
| Castle | Lava pits |
| Portal | A test chamber with a pillar in the middle |

Platforms stack up the arena, 3 or 4 tiles apart. The rare block sits above the highest middle platform.

Before the battle starts, the arena is checked: every spawn has ground, every ? block can be hit from below, every spawn and block can be reached by the bots' routes, and every ? block has 3 empty tiles above it. If 40 arenas in a row fail, the theme's fixed layout is used instead.

## ? blocks

A ready block shows a roulette of its items, changing every 0.2 seconds. A block on cooldown shows the seconds left. You can still bump it, but nothing comes out.

| Block | Where | Cooldown | Items |
|---|---|---|---|
| **Spawn block** | 3 tiles above each spawn | 10 s | Fire Flower, Hammer Suit, Boomerang Flower |
| **? block** | Middle area | 15 s | Super Leaf, Tanooki Suit, Superball Flower |
| **Rare block** | Top middle | 30 s | Blue Shell, Super Star, Cape Feather |

`removecooldowns` in [[Nitpicks|5-Settings-(Nitpicks)]] turns cooldowns off entirely.

## Combat rules

* **Power-ups apply instantly**, with no grow animation. Picking one up while small gives you that power-up straight away.
* **Hits always damage, never kill outright.** Powered-up drops to Super, Super drops to small, small dies.
* **1 second of invincibility** after a power-up, a respawn or a hit.
* **Projectiles and tails** (fireballs, superballs, hammers, boomerangs) hurt everyone except whoever threw them.
* **Super Star and fast Blue Shell** hurt anyone who touches you, but you can still be hurt. Two Blue Shells bounce off each other.
* **Tanooki statues** can't be hurt and hurt anyone who touches them.
* **Head stomps** work on other players. The one underneath takes damage if they can be hurt. The one on top is never hurt by the stomp. After a stomp, those two can't hurt each other by touch for 0.25 seconds.

## Lives, knockouts and winning

* Lose your last life and you're out. Your viewport goes, and the others slide and resize to fill the space. The last viewport always stays, fading out if its player is out.
* A **knockout** goes to whoever hit you, as long as you die within 4 seconds of that hit (falling into a pit counts). The HUD shows lives and knockouts for everyone and marks bots with "CPU".
* **Comeback code.** A human who's out can enter **Up, Up, Down, Down, Left, Right, Left, Right, Run, Jump** with their own controls to come back with 3 lives (1 in sudden death). Once per battle.
* When one player is left, everything freezes for 3 seconds (except players still mid-death), then the results screen says **pN wins!** and plays the battle clear theme. It stays up until the theme ends, for at least 4 seconds. Themes longer than 15 seconds are cut off.
* The score is the total knockouts of all human players. Bot knockouts don't count, unless only bots played, in which case it's the winner's knockouts.

## The timer

* Below 100 seconds, the music stops, the low-time sound plays and a fast version of the battle music takes over. The star theme speeds up too.
* If a song has no fast version, the game time-stretches it to 1.25x speed at the same pitch, in the background when the battle starts. With `classicspeedupfastmusic`, it's just played faster, which raises it by just under 4 semitones.
* Under 5 seconds, the timer becomes a big number in the middle of the screen with a beep each second.

### Sudden death

If time runs out with more than one player still in:

1. "time up!" shows, then "sudden death!" 1.5 seconds later. Nobody can move.
2. After 3 seconds the game fades to a small 25x15 arena in the same theme, with no ? blocks.
3. Everyone still in starts small with 1 life. Knockouts carry over.
4. After 3-2-1-go, the low-time sound plays and the fast music starts. Last one standing wins.

If time runs out with fewer than two players in, the winner is whoever has the most lives (being alive beats waiting to respawn), then the most knockouts. Still tied? It's a draw.

## Bots

Bots plan routes between platforms. They jump gaps (backing up for a run-up on wide ones), drop down from platforms and won't walk into pits. They chase items and ? blocks, especially when small, and fight whoever's closest. Anything they can't reach in 6 seconds gets ignored for 10.

They jump over incoming projectiles, run from Super Stars and fast Blue Shells, and hop over Tanooki statues. They stick with a target unless another is clearly closer. With `infinitefireballs`, they shoot faster, but never faster than a human could mash.

### Bot difficulty

Stats are blended between the anchor levels (1, 5, 10, 15, 20, 23 and 25), so each level is a small step up.

| # | Level | Notes |
|---|---|---|
| 1 | Complete Noob | Slow to decide, stands around, barely shoots, never dodges. |
| 2 | Clueless | |
| 3 | Rookie | |
| 4 | Beginner | |
| 5 | Amateur | The old **Easy**. Dodges about one projectile in seven. |
| 6 | Trainee | |
| 7 | Apprentice | |
| 8 | Novice | |
| 9 | Learner | |
| 10 | **Skilled** | Default. The old **Normal**. Dodges half the projectiles it sees. |
| 11 | Competent | |
| 12 | Experienced | |
| 13 | Veteran | |
| 14 | Elite | |
| 15 | Expert | The old **Expert**. Starts leading shots, spotting stomps and fighting in the air. |
| 16 | Master | |
| 17 | Grandmaster | |
| 18 | Champion | |
| 19 | Conqueror | |
| 20 | Legend | Beyond the old **Super Expert**. Nearly always dodges stomps, hunts the weakest player. |
| 21 | Mythical | |
| 22 | Immortal | |
| 23 | Godlike | Beyond the old **Godmode**. Every trick, every time. |
| 24 | Omnipotent | |
| 25 | THE UNDEFEATABLE | Reacts in hundredths of a second, sees projectiles from 9 tiles, shoots from anywhere. |

What scales with level:

| Stat | Range |
|---|---|
| Thinking time | 1.6 s down to 0.04 s |
| Time between shots | 2.5 s down to 0.03 s |
| Shooting range | 4 tiles up to the whole arena |
| Dodge chance | Never up to always |
| Projectile spotting | 2 tiles up to 9 |
| Flee distance from stars and shells | 2 tiles up to 14 |
| Standing around | Happens at low levels, gets rarer after Skilled, gone by Expert |

From **Expert** up, bots also learn to:

* **Aim ahead** by up to just over half a second.
* **Dodge stomps** by stepping out from under someone landing on them. Legend nearly always does; Godlike and up always do.
* **Focus** the weakest target they can hurt, skip items someone else will clearly reach first, and only bother with the rare block once powered up.
* **Get aggressive** and fight nearby players instead of looting once powered up. At the top, always.
* **Fight in the air**: hop to shoot someone above, shoot down, shoot mid-jump and jump at airborne players.
* **Stay bold**: hold their ground against a Super Star or Blue Shell while still blinking. Always from Legend up.

Godlike, Omnipotent and THE UNDEFEATABLE go for ? blocks 80%, 85% and 90% of the time when they aren't fighting. Others pick their greed at random.

## Custom music

See [[Custom Battle Music|3-Minigames-(Custom-Battle-Music)]].
