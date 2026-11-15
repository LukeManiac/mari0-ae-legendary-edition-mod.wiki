# Shaders

Shaders are full-screen effects. Pick them in **Options**, and in Legendary Edition you can also **change them while playing**. Two shader slots can be active at once.

Shaders now also apply to overlays, and the old crash when drawing scissored objects with a shader on is fixed.

## New in Legendary Edition

| Shader | File | Look |
|---|---|---|
| Anamorphic | `anamorphic.frag` | Cinema lens: 2.39 bars, teal-and-orange grade, horizontal streaks off bright pixels, fine grain |
| Bullet Time | `bullet-time.frag` | Cold, desaturated slow-motion with a radial zoom smear and dark vignette |
| Cyberpunk | `cyberpunk.frag` | Teal shadows, hot pink and yellow highlights, neon bloom, colour fringing and the odd short glitch tear |
| Dragan | `dragan.frag` | Crushed, sharpened portrait grade with hard contrast |
| Dreamy Glow | `dreamy-glow.frag` | Soft bloom from bright areas with a light pastel lift |
| Drunk | `drunk.frag` | Swaying, breathing screen with double vision and a slow rolling wave |
| Dune | `dune.frag` | Burnt-orange desert gradient, hazy blacks, soft bloom, heat ripple and blowing sand |
| FlipX | `flip-x.frag` | Mirrors the picture left to right (controls stay normal) |
| FlipY | `flip-y.frag` | Mirrors the picture top to bottom (controls stay normal) |
| Gameboy | `gameboy.frag` | Four-shade green LCD with Bayer dither and a faint pixel grid |
| Glitch | `glitch.frag` | Mild tearing, colour split and bursts of random coloured squares |
| Heat Haze | `heat-haze.frag` | Rising shimmer, stronger near the bottom, warm grade and ember glow |
| Hologram | `hologram.frag` | Cyan cast, rolling scan bands, jitter and a little RGB split |
| Hotline | `hotline.frag` | Swaying, beat-pulsing (~130 bpm) neon pink and cyan with colour splits on each hit |
| Lightning | `lightning.frag` | Rare storm flashes with a jagged bolt and a small UV kick |
| Limbo | `limbo.frag` | Grey silhouettes in cold fog with top light, ground mist, heavy grain and vignette |
| Matrix | `matrix.frag` | Green grade with falling digital rain |
| Neon-chase | `neon-chase.frag` | Wet neon night: teal shadows, magenta highlights, pixel rain and bokeh |
| Old-film | `old-film.frag` | Sepia silent film with weave, flicker, grain, scratches and dust |
| Pip-Boy | `pipboy.frag` | Curved green terminal screen with banded tones, scanlines, rolling refresh and flicker |
| Pixel Grain | `pixel-grain.frag` | Posterised channels with ordered dither |
| Poison | `poison.frag` | Sickly pulsing grade with pixel bubbles rising |
| Posterize | `posterize.frag` | Photoshop-style posterise |
| Sin City | `sincity.frag` | Hard black and white with only red left in colour, grain and vignette |
| Snowfall | `snowfall.frag` | Three layers of pixel snow over a cold blue grade |
| Terminator | `terminator.frag` | Red machine vision with scanlines, a scan bar, corner brackets and readouts |
| Thermal | `thermal.frag` | Heat camera palette from black-blue to white-hot, with sensor noise |
| Tilt Shift | `tilt-shift.frag` | Miniature look: sharp middle, blurred top and bottom, extra saturation |
| Tron | `tron.frag` | Near-black picture with glowing neon edges and a pulsing circuit grid |
| Underwater | `underwater.frag` | Wave distortion, blue-green tint, depth fade and caustic light |
| Vaporwave | `vaporwave.frag` | Navy-to-pink gradient map, chromatic offset and scanlines |
| VHS | `vhs.frag` | Worn tape: colour bleed, line jitter, tracking band, noise and soft scanlines |

## Carried over from Mari0 AE

`blcknwht`, `crt`, `crt-simple`, `curvature`, `dotnbloom`, `edges`, `hdr-tv`, `heavybloom`, `hq2x`, `hq4x`, `invert`, `invert-hue`, `invert-lum`, `neon`, `neon-edges`, `phosphor`, `phosphorish`, `pip`, `pixellate`, `pixellate2`, `radialblur`, `scale4xhq`, `scanline-3x`, `scanline-4x`, `scanlines2`, `seperator`, `simplebloom`, `technihue1`, `technihue2`, `tint-edges`, `waterpaint`

## Adding your own

The game lists every file in the `shaders/` folder, so dropping a new `.frag` file there adds it to the list.
