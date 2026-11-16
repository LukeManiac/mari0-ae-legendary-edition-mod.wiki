# Camera and Splitscreen

All of these are switched on in [[Nitpicks|5-Settings-(Nitpicks)]] (`alesans_entities/nitpicks.json`).

## Splitscreen

```json
"splitscreenmultiplayer": true
```

Each local player gets their own viewport instead of sharing one screen.

* With two players, viewports sit side by side. Add `"horizontalsplitscreenviewports": true` to stack them top and bottom for a wider view.
* Camera boundaries, on-screen object checks and player coordinates (**F9**) all work per viewport.
* The player using the mouse aims exactly at the cursor in their own viewport.
* Fireballs, superballs, iceballs, hammers and boomerangs last as long as they're in the course, not just on the shared camera.
* Enemies that delete themselves off screen no longer vanish the moment a player dies.
* Off-screen player markers show an expanded view with nearby objects.
* Viewports can be downscaled. This can look a bit odd at window scale 3.

[[Rival Rumble Royale|3-Minigames-(Rival-Rumble-Royale)]] always uses splitscreen, whatever this nitpick says.

## Shared camera modes

If you're not using splitscreen, these change how the single camera follows a group.

| Nitpick | Behaviour |
|---|---|
| *(none)* | Classic Mari0 AE camera. |
| `centercamera` | Picks the centred camera mode when loading a mappack. |
| `completelycenteredcamera` | Locks rigidly onto the furthest player, tracking their standing hitbox even when they crouch. Glides over when a player dies or goes through a portal. |
| `modernmultiplayercamera` | Follows the average position of all players. If everyone's off screen it switches to the furthest player. Always moves smoothly, including on deaths and portal trips. |

With either of the last two, teleports done by custom enemies or the animation `setxsety` action glide the camera the same way portals do.

Vertical scrolling no longer depends on the furthest player along X, and vertical camera seeking has been toned down so you're less likely to end up off screen.

## Camera smoothing

```json
"camerasmoothing": true,
"backwardsmoothing": true
```

* **`camerasmoothing`** works out where the camera would normally go, then eases towards it, so it trails slightly behind you. The speed is `camerasmoothingspeed` in `variables.lua` (higher is faster; it's 4 in the current code).
* **`backwardsmoothing`** flips that trail into a lead, so the camera looks ahead in the direction you're moving. It only works with `camerasmoothing` on. If you turn it on alone, a notice tells you when the game starts.

The smoothed camera never goes past the edges of the course. Splitscreen viewports are smoothed too. The editor camera is never smoothed. Anything that moves the camera by itself, like loading a map or a camera snap, restarts the smoothing from there.

In Rival Rumble Royale, cameras stay locked to their players for the whole 3-2-1 countdown and smoothing starts at **go!**.
