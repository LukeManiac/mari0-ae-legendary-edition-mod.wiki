# Contributing and AI Policy

## Contributing

Contributions are welcome. When you send one:

1. Keep changes focused and easy to follow.
2. Test them on Mari0 AE v13.2 with LÖVE 11.5.
3. Keep existing credits and attribution.
4. Document new gameplay features or Course Maker objects. This wiki is a good place.
5. Keep the existing project structure.
6. Put new assets in the right resource folders.
7. Keep Lua systems grouped by the gameplay they belong to.

### Dev setup

* Mari0 AE v13.2
* LÖVE 11.5
* A Lua-aware code editor
* A clean working copy of the repo

Run the game straight from the repo folder with `love .`.

## AI policy

Legendary Edition isn't against AI. It's fine for light, supporting work:

* Suggestions
* Developing ideas
* Creative help
* Brainstorming
* Other small tasks

### Custom enemies

Most AI models struggle with **custom enemies**. They tend to write their own `customtimer` functions instead of using the game's existing `customtimer` code, which leads to behaviour that doesn't match the game's logic.

A model *can* get it right, but it usually takes a lot of references in the prompt, regenerating whenever a flaw shows up, and careful checking of every result. Writing the enemy yourself is usually more reliable.

**Rule of thumb:** AI can help with ideas and small tasks, but custom enemy code should be written and maintained by a person. Human-written enemies can have bugs too, and finding and fixing them is part of making sure they work with the game's handling.

If you still want AI to write one, give a capable model access to the game's source, by uploading the `.love` or giving GitHub Copilot the project folder, so it can follow the existing logic. It's still not recommended.

### AI detection

AI detectors aren't reliable. Most return random or inconsistent results, so don't treat them as proof of anything.
