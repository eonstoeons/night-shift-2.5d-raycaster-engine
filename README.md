# NIGHT SHIFT Engine

**A retro 2.5D raycaster starter for early-90s-style horror boomer shooters in the browser.**

It runs as one HTML file: no installs, no server, no internet. It's built so AI coding agents (Claude Code, ChatGPT, Codex, Cursor) can read it, change it and make new games from it.

By **eons2eons**. MIT licensed.

![The engine running NIGHT SHIFT](docs/screenshot.png)

## Play it
Download `dist/night-shift.html` and double-click it. Any modern browser works, offline.

**Controls (keyboard):**
| Key | Action |
|---|---|
| W / S | Move |
| A / D | Strafe |
| ← / → | Turn |
| ↑ / ↓ | Look up and down |
| Space | Fire (hold to keep firing) |
| R | Reload |
| F | Flashlight |
| Enter / Esc | Menus and pause |

## What the engine does today
- **Renderer:** a software 2.5D raycaster drawing at 480×270 with crisp pixel scaling.
  - textured walls, floors and ceilings, and sliding doors;
  - look up and down;
  - depth-sorted billboard sprites, hidden column by column behind walls;
  - a light map with flickering lamps, plus a per-pixel flashlight cone.
- **Sprites:** pre-rendered creature sheets (front, side and back views; idle, walk, attack, hurt and death), first-person hands and weapon, and 40 props.
- **Enemies:** 3 types (stalker, crawler, brute boss). They wake by sight, sound or zone, patrol, path-find around walls, chase and attack.
- **Gameplay:** a pistol with magazine, reload and muzzle flash; a flashlight; doors and keycard doors; ammo, medkit and keycard pickups; readable notes; an objective chain; a boss bar; an exit trigger.
- **Sound:** 57 MP3s on 3 volume buses (music, environment, weapons and creatures), with random ambient horror sounds and seamlessly looped music.
- **UI:** title, pause, audio settings, game over, victory, a HUD, objectives and notes.
- **Game loop:** fixed 60 Hz steps; an attract mode behind the title screen.
- **Data-driven:** the level, sprite sheets, textures and sound levels live in JSON.

## How the repo is laid out
```
dist/night-shift.html      the playable game (built)
src/                       the game code, one file per module (read docs/ENGINE.md)
  engine/                  core, render, audio, input
  game/                    level, game, ui, main
  index.template.html      page + CSS, with two placeholders the build fills
assets/
  images/*.png             sprite sheets, textures, hands, props
  audio/*.mp3              all sounds and music
  data/*.json              level.json, sprites.json, textures.json, audio.json
  manifest.json            which files get packed, in order
tools/
  build.py                 packs src/ + assets/ into one HTML file
  unpack.py                unpacks any standalone build back into src/ + assets/
docs/                      engine guide, data formats, making a new game, roadmap
AGENTS.md / CLAUDE.md      instructions for AI coding agents
```

## Build
Requires Python 3.8+, standard library only.
```
python tools/build.py                 # writes dist/night-shift.html
python tools/build.py dist/mygame.html
```
Edit files in `src/` and `assets/`, then build. **Never edit the 7 MB HTML by hand.** If you only have a standalone HTML file, run `python tools/unpack.py game.html` first.

## Making your own game with AI
Read [docs/NEW_GAME.md](docs/NEW_GAME.md). It has ready-to-paste prompts for a new level, enemy, weapon or setting, and for turning this into a whole new game.

## Docs
- [docs/ENGINE.md](docs/ENGINE.md): how the code works, module by module
- [docs/DATA_FORMATS.md](docs/DATA_FORMATS.md): level, sprite, texture and sound formats
- [docs/NEW_GAME.md](docs/NEW_GAME.md): making new boomer shooters from this
- [docs/ROADMAP.md](docs/ROADMAP.md): what's planned (six-weapon arsenal, mouse look, save/load, more levels)
- [ASSETS.md](ASSETS.md): where the art and sound come from

## License
Code: MIT (see [LICENSE](LICENSE)). Assets: see [ASSETS.md](ASSETS.md).
