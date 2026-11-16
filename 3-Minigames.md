# Minigames

Legendary Edition adds a **Minigames** tab to the mappack menu, next to Local, DLC and Daily Challenge.

| Minigame | Players | In one line |
|---|---|---|
| [Rival Rumble Royale](3-Minigames-(Rival-Rumble-Royale)) | 1 to 4, plus bots | Four-player battle. Grab power-ups and be the last one standing. |
| [Boo Baffler Bash](3-Minigames-(Boo-Baffler-Bash)) | 1 | Find the right Boo in a crowd before time runs out. |
| [Snake Slither Scramble](3-Minigames-(Snake-Slither-Scramble)) | 1 | Snake, but with a snake block. Fill every tile. |
| [Jumping Juggle Jamboree](3-Minigames-(Jumping-Juggle-Jamboree)) | 1 | One jump. Keep bouncing on enemies and never touch the ground. |
| [Block Beat Bonanza](3-Minigames-(Block-Beat-Bonanza)) | 1 | Simon Says with ? blocks. |

## The Minigames tab

* Each option shows a 192x50 graphic from `graphics/minigames/<id>.png` with the title and tagline over it.
* Pick a minigame to see its description and its settings (checkboxes, dropdowns and sliders) where the search bar usually is. If they don't fit, the box scrolls with a scrollbar or the mouse wheel.
* Right-click any slider to type a number.
* Under that is the highscore list for the selected game, best first.

## How a minigame plays

* Minigames run inside the normal game with the built-in graphics and sounds. Mappacks can never override them.
* Most use Super Mario Maker physics. Rival Rumble Royale uses the game's own.
* The score sits centred at the top of the screen. Big numbers are shortened: K, M, B, T, Qa, Qi, Sx, Sp, Oc, No, then the -illions up to Ce (centillion) and UCe. A googol shows as 10DTg. The full number is still saved.
* The pause menu has **Restart** and **Menu**.

## Winning, losing and highscores

* A win plays a fanfare with falling confetti. A loss plays the losing sting. Then you go back to the Minigames tab.
* Endless games have no real win, so losing with more than 100 points (`victoryscore` in `minigames.lua`) counts as a victory.
* A new highscore always gets the winning fanfare, even if you lost.
* Scores are saved to `alesans_entities/minigame_data.json` as `{"Minigame Name": [scores, oldest first]}`. Scores of 0 are never saved, and old ones are cleaned out of the file.
* Quitting from the pause menu asks **save highscore?**. **Yes** saves and quits, **No** quits without saving, **Cancel** goes back to the pause menu. With a score of 0 it just quits.

## Minigame nitpicks

These [[Nitpicks|5-Settings-(Nitpicks)]] change how the minigames play:

| Key | Affects |
|---|---|
| `alwaysinfinitetime` | Boo Baffler Bash timer never goes down |
| `alwaysinfinitelives` | Jumping Juggle Jamboree ground is safe; Block Beat Bonanza revives are free |
| `orderedmovementtypes` | Boo Baffler Bash movement in a fixed order |
| `immortalcombometer` | Boo Baffler Bash bonus always full |
| `invinciblesnake` | Snake Slither Scramble snake can't crash |
| `probabilitypasser` | Snake Slither Scramble pickups appear instantly |
| `multiplejumping` | Jumping Juggle Jamboree unlimited full-height jumps |
| `removecooldowns` | Rival Rumble Royale ? blocks have no cooldown |
| `classicspeedupfastmusic` | Rival Rumble Royale fast music is sped up, not time-stretched |
| `infinitefireballs` | Rival Rumble Royale players and bots can spam projectiles |
