# Boo Baffler Bash

> *Find the Boo shown at the top of the screen and click it before time runs out.*

## How it plays

* You start with **10 seconds**.
* The HUD is a see-through box in the middle of the top of the screen: score and round on the left, the Boo to find in the middle, the clock on the right.
* Click the right Boo. Clicking a wrong one marks it with a red cross.
* Each round adds more Boos, and they get a little faster, up to 50% faster.

## Time bonus

Finding the Boo quickly wins time back:

| Found within | Time bonus | Points |
|---|---|---|
| 3 seconds | +5 s | 5 |
| 6 seconds | +4 s | 4 |
| 9 seconds | +3 s | 3 |
| 12 seconds | +2 s | 2 |
| 15 seconds | +1 s | 1 |
| later | none | 1 |

A bonus meter under the HUD shows what you'll win. It drains as the round goes on and shifts from green to yellow to red. The bonus ticks onto the clock in small steps with a ring sound.

## Found animations

When you find the Boo, every other Boo vanishes in a puff and the found one leaves with one of ten random animations. When time runs out, every Boo plays one.

| Animation | What happens |
|---|---|
| Fade | Grows and fades out |
| Fall | Flips and drops off screen |
| Poof | Vanishes in smoke |
| Spin | Twirls faster and faster, puffs up and shrinks away |
| Rocket | Crouches, then blasts off the top with a smoke trail |
| Squash | Flattens like a pancake, springs back a little, fades |
| Melt | Wobbles and melts into a puddle that dries up |
| Shatter | Turns icy, shakes harder, breaks into four pieces |
| Burst | Puffs up, flashes white, pops into sparkles |
| Dash | Leans back and zooms off the side, leaving afterimages |

Modders can add more to the `BOO_FOUND_ANIMS` table in `minigames.lua`. Each entry has a `start` function (plays its sound) and an `update` function (runs every frame until done). New entries join the random pick automatically.

## Movement types

Every round picks a movement type at random, never the same one twice in a row.

| Type | Boos... |
|---|---|
| Shy | near your cursor freeze and turn see-through; the rest creep towards it |
| Circle | fly in rings, some clockwise, some anticlockwise |
| Chain | follow each other in long lines |
| Wave | drift sideways and bob, wrapping around the edges |
| Lanes | slide in rows, each row the opposite way to the next |
| Spiral | spin around the middle, out to the edges and back |
| Flock | move in groups like a school of fish |
| Shuffle | sit still, then all zoom and swap places |
| Teleport | vanish in smoke and pop up elsewhere |
| Flee | run from your cursor, so you have to corner them |
| Phase | fade almost invisible, then come back |
| Swing | hang on faint strings and swing like a pendulum wave |
| Super Random | each do their own thing (drift, wander, zigzag, orbit, bob, dash, teleport, flee, chase, freeze, fade, jitter) and switch every 3 to 5 seconds |

## Nitpicks

* `orderedmovementtypes`: goes Shy, Circle, Chain, Wave, Lanes, Spiral, Flock, Shuffle, Teleport, Flee, Phase, Swing, then loops. Never Super Random.
* `immortalcombometer`: the bonus meter stays full, so every find is +5 seconds.
* `alwaysinfinitetime`: the clock never goes down. Finds still add bonus time.
