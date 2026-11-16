# Gameplay Changes

This page covers what's different when you play normal courses. For camera and splitscreen, see [[Camera and Splitscreen|2-Playing-(Camera-and-Splitscreen)]]. For the full list of small fixes, see the [[Changelog|6-Project-(Changelog)]].

## Movement

* **Air turning in shoes.** Mario can turn around in mid-air while wearing a Goomba shoe, stiletto or Dry Bones shell. Ground turning works as before.
* **No more shoe midair jumps.** Bouncing off an enemy in a Goomba shoe, stiletto or Dry Bones shell no longer lets you jump again in mid-air.
* **Corner clipping near semisolids.** Hitting a block's corner now only checks tiles that are solid from below, so a treetop next to a block won't bonk you any more.
* **Pipes and doors** unduck you when you enter. Vertical pipes keep you on your idle pose, you leave pipes faster when going to another subzone, and the pipe sound plays on the way out too.
* **Water.** Your animation resets as soon as you enter water or fall while underwater. The underwater check also runs while you climb vines or fences. Try `smwwaterphysics` in [[Nitpicks|5-Settings-(Nitpicks)]] for Super Mario World swimming.
* **Autoscroll borders** stop you dead (speed 0) and reset you to idle if you're on the ground.
* **Jumping up through semisolids.** Moving up through a top-only object (moving platform, tracked object, custom `platform` enemy, seesaw or donut) without holding jump no longer snaps you onto its top. You only land on it when you come back down.
* **Optional:** `noairspeedcap` lets you build to full run speed in the air. `consistentvinespeed` makes climbing down vines as fast as climbing up.

### Inertia physics

Turn on `inertiaphysics` and anything moving that carries you passes its speed on when you leave it.

* It works on moving platforms, objects on tracks, custom `platform` enemies, Big Moles, Shy Guys, seesaws and snake blocks. Seesaws and snake blocks only pass on up and down speed.
* **Getting off:** the object's sideways speed is added to yours. If it was going up, its upward speed is added to your jump, or you keep whichever is faster when you fall off.
* **Getting on:** landing on a moving object with speed from another one makes your speed relative to the new one, so you don't slide off. Landing from the ground works as normal.
* Landing on anything that isn't moving puts your speed back to normal.
* Pipes, cutscenes, dying and sideways gravity drop the object without flinging you. Only players are affected.

## Raccoon and Tanooki

The flying now plays much more like Super Mario Bros. 3.

* **Tap to fly.** Holding jump no longer lifts you. You have to press jump for each flap.
* **P-meter.** It fills after 1.1 seconds at full running speed (`raccoonplanefull`), which is when P-speed kicks in.
* **Keeping P-speed.** Running at full speed on the ground keeps it on. Landing while still at full speed keeps it, with a full meter. In the air, it drains as before. Any flight ends when you land.
* **Stomp refills.** Stomping any enemy at P-speed refills the meter and gives a flight its full time back.
* **Flapping.** Every flap plays all three flying frames over 0.3 seconds (`raccoonflaptime`), even while falling. Pressing jump again mid-flap carries on from the current frame.
* **Flying on Yoshi.** Raccoon and Tanooki Mario can fly while riding Yoshi, and stomps on Yoshi keep P-speed too.
* **Tanooki statue.** Hold **Down** and press **Run**. Let go of Run to turn back. Statues stay invincible after the blinking ends, and a Super Star wearing off returns you to statue colours.
* When the tail wag finishes you go back to your jump pose, or your fall pose if the character has fall frames.

## Power-ups and damage

* **Power-up changes keep your duck.** Changing form while ducking keeps you ducking, on the ground or in the air. The classic small-to-big animations still show you standing, then you duck again straight after.
* **Blinking carries over.** Changing form while blinking after a hit keeps your invincibility timer going.
* **Clean form changes.** Changing form ends any animation the new form doesn't have. For example, getting hit mid tail whip ends the whip and its hitbox.
* **Custom power-ups** no longer leave old colours or the `fireenemy` property behind. Two `fireenemy` power-ups followed by a hit drops you to Big Mario, as it should.
* **Stomp chains** score 100, 200, 400, 500, 800, 1000, 2000, 4000, 5000, 8000, then a 1-up per stomp, the way they used to.
* **Invincibility blinking** looks closer to the New Super Mario Bros. series. Quick testing from the Course Maker plays only the second half of it.
* **Losing a wearable** makes it roll backwards, and ditching one dismounts it instead of killing it.
* **Music priority:** Mega Mushroom beats Starman, which beats P-Switch. Course music comes back when fast star music ends.

### Modern size change animation

Turn on `modernsizechangeanimation` for Super Mario Maker 2 style transformations. The game still freezes while it plays.

* Each step lasts 1/8 of a second (`modernsizechangeparttime`). You keep the pose you were in, and hats scale with you.
* **Small to big** (small to big, tiny to small, small to hammer...): the new sprite squashes and stretches from your feet at 0.75, 0.625, 0.875, 0.75 and 1x height (`modernsizegrowscales`).
* **Big to small**: the old sprite goes 0.75, 0.875, 0.625, 0.75, 0.5x, then you end on the small sprite (`modernsizeshrinkscales`).
* **Big to big** (big to fire, fire to hammer...): new and old sprites and colours alternate until the last new one (`modernsizesuitparts`). Getting hit as a power-up under Mari0-Maker physics plays this too.
* Mega Mario, classic huge Mario and characters with health keep their own effects.
* The after-size-change jump still works: press jump in mid-air during a power-up and you get a silent jump when it ends.

Jumping during any size change no longer swaps your sprite. You stay in your current pose until the game unfreezes, with or without this nitpick.

### Don't freeze on size change

Turn on `dontfreezeonsizechange` and power-ups or hits only freeze **you**, like in SMBX2.

* You become the new size straight away and hang in place until the animation finishes, then carry on with your old speed.
* While frozen you're intangible to enemies, items and other players, but tiles, platforms, springs and doors are still solid.
* It works with both the classic and modern animations, and each lasts the same time as before.
* Hits still give blinking afterwards. Ducking carries on straight away. Leaving Mega Mario after a hit drops you to big.

## Enemies

These play more like their Super Mario Maker 2 versions.

* **Donut blocks** shake for 1 second (`donutfalltime`) before falling, instead of half a second. The shake is a smooth sine wave, 8 shakes a second (`donutoffsetspeed`).
* **Icicles** (small and big) tilt back and forth when a player below comes within 5 tiles (`icicleshakedist`), up to 18 degrees each way (`icicleshakeangle`). Within 2 tiles (`iciclefalldist`), they stop shaking, hold still for half a second, then fall. They stop shaking if everyone walks away. Hitting a big icicle from below starts the same half-second wait. Icicles that are set not to fall don't shake.
* **Thwomps** wait 0.25 seconds (`thwomprestwait`) after they get back to their spawn, or stop against a ceiling or wall with return to spawn off, before they can attack again. They keep the same sprite while they wait. Left-facing Thwomps only notice players whose x minus their width is less than their own x minus their width.
* **Monty Moles** that jump out of the ground keep their jump sprite until they land, and only start walking and chasing you after that.
* **Chain Chomps** wait 1 second before lunging. As soon as the wait starts, they point straight at you and lock on, then keep chomping without turning and lunge that way, even if you've moved. They never lunge downward (a player below gets a straight sideways lunge), and walls and ceilings stop them instead of letting them through. They stay pointed that way during the lunge, chomp twice as fast while attacking, then turn back upright on the way home. Every lunge the chain stops counts as a try at breaking free. When the count reaches `chainchompfreecount`, the stake gives way and the Chain Chomp runs off the way it lunged, with its broken chain trailing behind it. The links follow the path it took like a Wiggler's body, and it keeps bouncing along the ground instead of dropping through it.

## Yoshi

* Faces the same way you do.
* Smoother walk cycle, thanks to WilliamFrog.
* Mounting Yoshi resets the tongue.

## Multiplayer

### Flagpole

The flagpole waits for everyone now.

1. The first player to grab it hangs where they grabbed it. The timer stops, the music keeps going.
2. The flag comes down once every player is on the pole or dead, or after `flagpolewaittime` seconds (5 by default).
3. Then the music stops, the course end sound plays, and everyone on the pole slides down and walks to the castle.
4. Every grab scores its own flag points. The first player runs the time bonus, castle flag and fireworks.

Anyone who dies respawns at the furthest player. If that player is already on the pole, they respawn at the area's checkpoint, or the start. In single player nothing changes.

Finishing a course at the flagpole, an axe or a levelball also takes everyone off their Lakitu cloud.

### Pipes and doors

Warping works like Super Mario Maker 2. If one player enters a pipe or door that leads to another map, everyone has to enter that same pipe or door, and other warps are blocked until they do.

### Deaths

When one player dies, only the death sting plays, unless they were the last one standing.

## Mappack settings

* **Skip trans.** (`disabletransition`) in the Course Maker makes map changes instant during play. Editor transitions still play.
* **Daily challenges** use the built-in graphics and sounds unless the mappack sets `overridegraphics` or `overridesounds`. The old `overrideassets` sets both.
* Hidden options in the editor settings let you set the camera to **forward only**, turn the **coin limit** off, or use **one-time save files** (suspend files). The game warns you, since these can change how a mappack plays.

## Presentation

* **Intro.** Shows the author's name scaling in with a random motion curve, in a colour that pulses per letter. The jingle is picked at random from more than 50 sounds in `sounds/intro` (bitcrushed, chordium, flex and tiktok sets). The intro always plays to the end of its sound unless you use `skipintro`.
* **Transitions.** Fades and vignettes between the intro, menus, editor and maps. Pipes with no exit marker use a vignette centred on your spawn.
* **Pause menu.** Scales in and out with random motion curves. Saving no longer quits to the menu. Quit and save prompts list their options one under the other.
* **Loading and saving overlays** show while save data loads or writes, with extra loading messages.
* **Audio.** The game uses the Super Mario Bros. Deluxe soundtrack and has new or remastered sound effects for keys, 1-ups, fireballs, ice, helmets, magic, the raccoon plane, dialogue and more.
* **Shaders** can be switched while playing. See [[Shaders|2-Playing-(Shaders)]].
