# Custom Battle Music

You can add your own songs to the **Battle music** dropdown in [[Rival Rumble Royale|3-Minigames-(Rival-Rumble-Royale)]].

## Where to put it

Either of these works:

| Folder | Notes |
|---|---|
| `sounds/rivalrumbleroyalemusic` | Inside the game files |
| `alesans_entities/rivalrumbleroyalemusic` | In your save folder (`%appdata%/mari0` on Windows). The game creates it the first time the minigames menu lists music. |

If a song or pack in the save folder has the same name as one in the game, the save folder's version wins.

> The older `RIVALRUMBLEROYALE_README.md` in the repo mentions `sounds/minigames` and `alesans_entities/battleroyalemusic`. The game actually reads the `rivalrumbleroyalemusic` folders above.

## Songs and packs

* Every `.ogg` file becomes an option.
* A folder is a **music pack**. Its songs are listed as "Pack name- Song name", for example "Kirby VRC6 Music- Nightmare".
* Long names are shortened while the dropdown is closed (pack name first) and shown in full when it opens.

| File | What it does |
|---|---|
| `song.ogg` | A song. It loops. |
| `song-intro.ogg` | Optional. Plays once before `song.ogg`. |
| `song-fast.ogg` | Optional. The fast version when time runs low. |
| `song-fastintro.ogg` | Optional. Plays once before `song-fast.ogg`. `song-introfast.ogg` works too. |
| `starmusic.ogg` | Optional, in a pack. Replaces the star theme while this pack's song plays. `starmusic-intro.ogg` works too. |
| `starmusic-fast.ogg` | Optional, in a pack. Star theme when time is low. Without it, the star theme is sped up. |
| `battleclear.ogg` | Optional, in a pack. The win fanfare for this pack. |
| `pack.json` | Optional. Names, order and special songs (see below). |

If a song has no `-fast` version, the game makes one by time-stretching it to 1.25x speed at the same pitch. The `classicspeedupfastmusic` [[nitpick|5-Settings-(Nitpicks)]] plays it 1.25x faster instead, which also raises the pitch.

## pack.json

```json
{
    "name": "Kirby VRC6 Music",
    "order": 1,
    "Starman Theme": "kirby star",
    "Battle Clear": "level clear",
    "songs": [
        ["boss", "Boss"],
        ["skybattle", "Battle Across The Sky"]
    ]
}
```

| Key | Meaning |
|---|---|
| `name` | Pack name shown in the list. |
| `order` | Packs with an `order` come first, lowest first. Ties and packs without one are sorted alphabetically. |
| `songs` | `["file name without .ogg", "name in the list"]`, in list order. |
| `Starman Theme` | A song in this pack that replaces the star theme. Its `-intro` works too. |
| `Battle Clear` | A song in this pack that plays when the battle ends. Its `-intro` works too. |

* Song names in `Starman Theme` and `Battle Clear` can include `.ogg` or not, and the key names ignore capitals. Those songs are hidden from the list.
* If a key is missing or points at a file that isn't there, the pack's `starmusic.ogg` or `battleclear.ogg` is used. If those aren't there either, the built-in versions play.
* A broken `pack.json` is ignored.

## Names without pack.json

Names come from the folder and file names: `my_song.ogg` becomes **My Song**.

## Replacing the built-in songs

Put `overworld.ogg`, `underground.ogg` or `castle.ogg` **directly** in a music folder to replace the built-in song. Inside a pack folder they're just songs of that pack ("My Pack- Overworld"), and the built-in ones stay.

## Example

```
rivalrumbleroyalemusic/
├── my_song.ogg
└── my pack/
    ├── pack.json        "Starman Theme": "star", "Battle Clear": "win"
    ├── boss.ogg
    ├── boss-intro.ogg
    ├── star.ogg
    └── win.ogg
```

This gives you **My Song** and **My Pack- Boss** in the list. Picking the Boss song also swaps the star theme for `star.ogg` and the victory fanfare for `win.ogg`.

## Fast music and intros elsewhere

The `-intro`, `-fast` and `-fastintro` naming also works for a mappack's `music` folder and `music.ogg` / `music1.ogg` files, in `.ogg` or `.mp3`, and for built-in names like `starmusic-intro`. In normal courses, fast music starts as soon as the low-time sound ends, even while the timer is stopped (in a pipe, say).
