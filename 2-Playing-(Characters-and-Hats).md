# Characters and Hats

## Built-in characters

Legendary Edition ships with five characters in `alesans_entities/characters`:

| Character | Notes |
|---|---|
| **Mario** | Colourables fixed. |
| **Luigi** | Has his own sprites now, not a Mario recolour. |
| **Toad** | Sprites by NH1507. Off-palette running arms in his cape sprites fixed. |
| **Toadette** | Sprites by NH1507. |
| **Chell** | |

Each one has sprite sheets for every form: small, big, tiny, skinny, fire/flower, hammer, boomerang, frog, raccoon, tanooki, cape and shell.

## Custom characters

A character is a folder in `alesans_entities/characters` with a `config.json` and its `*animations.png` sheets. The `config.json` sets things like:

```json
{
    "name": "luigi",
    "colorables": ["hat", "hair", "skin"],
    "colors": [[225,32,0], [134,112,0], [252,151,58]],
    "walkacceleration": 6,
    "runacceleration": 12,
    "jumpforce": 17.6
}
```

You can also give the walking animation a numeric speed value.

If your character uses colourable layers, the [[Character Formatter|4-Creating-(Utils)#character-formatter]] in Utils will split your sheets into `animations0.png`, `animations1.png` and so on for you, based on the `colors` list.

## Hats

Hats live in `alesans_entities/hats`. Each has a `.json`, a small graphic and a big graphic.

**New in Legendary Edition:** the **Poncho** and **Aviator** hats from *Super Mario Odyssey*.

Full list: aviator, bakerboy, banana, batter, beanie, bestpony, bird, blooper, bombingrun, bonk, bonkboy, crown, drseuss, familiarfez, flippedtrilby, goodnewseverybody, indian, jetset, koopa, milkman, officerhat, poncho, sailor, santahat, shyguy, standard, superfan, toilet, tophat, towering1, towering2, towering3, troublemaker, tyrolean, whoopee.

Changing your hat saves the game. With `modernsizechangeanimation`, hats scale with you during the animation so they stay on your head.

### Hat JSON

```json
{
    "i": 34,
    "x": 5,
    "y": -2,
    "height": 3,
    "graphic": "poncho",
    "bigx": -5,
    "bigy": -5,
    "bigheight": 4,
    "biggraphic": "ponchobig"
}
```

| Key | Meaning |
|---|---|
| `i` | Hat number |
| `x`, `y` | Offset on small characters |
| `height` | How much the hat adds to the head height (for stacking) |
| `graphic` | Small image name, without `.png` |
| `bigx`, `bigy`, `bigheight`, `biggraphic` | Same, for big characters |

## Skins and portal colours

Change skin colours and portal hues with the arrow keys or **WASD**. Letting go of the key saves the game. Use `customportalcolors` in [[Nitpicks|5-Settings-(Nitpicks)]] to see your portal colours in single player.
