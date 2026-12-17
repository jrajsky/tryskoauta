![Tryskoauta: rocket cars racing through a crystal cave](screenshots/banner.png)

# Tryskoauta

**Rocket cars without wheels.** Tryskoauta ("jet cars" in Czech) is a side-view pixel-art racing game for the browser. Your car has no wheels, only two rocket thrusters that you aim in any direction with the mouse, and gravity is always pulling you down. Think Lunar Lander crossed with a race against four computer rivals through caves, over lava and across the open sky.

### ▶ [Play it in your browser](https://jrajsky.github.io/tryskoauta/)

Nothing to install. It runs on desktop (mouse) and on tablets (touch). The game speaks English, or Czech if your browser prefers Czech or Slovak (add `?lang=en` or `?lang=cs` to the address to choose).

![Five cars racing over the floating island](screenshots/race-floating-island.png)

## How to play

- **Aim with the mouse** and **hold the left button** to fire the thrusters. The car flies towards the cursor. On a tablet, steer with the joystick in the bottom-right corner.
- **Watch the heat.** Burn too long and the thrusters overheat: the engine coughs, smokes and cuts out. Every overheat also wears the engines out for the rest of the race.
- **Don't hit things hard.** A hard crash or a dip in lava wrecks the car, and you respawn a little way back.
- **Follow the green arrows.** A lap only counts along the route. If you stray or turn round, an arrow by your car shows the way back.

| Key | Action |
| --- | --- |
| Esc / P | pause (resume, restart or back to the menu) |
| R | back onto the track |
| N | restart the race |
| Z | sound on/off |
| F | fullscreen |
| T | physics tuning panel, for tinkerers |

## What's inside

**Six race tracks.** Each is 3 laps against 4 rivals, and the direction is picked at random every race.

| | Track | |
| --- | --- | --- |
| 🪨 | **Jeskyně** (Cave) | a winding cave with an explorers' camp, glowing mushrooms and bats |
| 🏝️ | **Létající ostrov** (Floating Island) | open sky and farmland around a floating island |
| 🌋 | **Sopka** (Volcano) | lava pits that wreck you and hot air that lifts you but heats your thrusters |
| ❄️ | **Ledová jeskyně** (Ice Cave) | icicles, snowmen, an igloo and penguins that scatter when you come close |
| ⛏️ | **Důl – křižovatka** (Mine Crossing) | a figure-eight mine whose tunnel crosses itself, with TNT that really explodes |
| 🏜️ | **Pouštní kaňon** (Desert Canyon) | the longest track: mesas, a canyon and floating rock slabs |

The four tunnel tracks also have a hidden **shortcut**, a side shaft with an updraft that carries you through.

**Zkouška pilota (Pilot Test).** A timed tutorial in a hangar with nine precision tasks: take off, land on a pad, light birthday-cake candles with your exhaust flame, push a barrel onto a target, thread a tunnel and more.

**Rivals with personalities.** Kometa, Blesk, Meteor and Turbína each fly their own car and take their own risks. They overheat too, and sometimes they decide to take the shortcut.

| | |
| --- | --- |
| ![Desert Canyon](screenshots/desert-canyon.png) | ![Ice Cave](screenshots/ice-cave.png) |
| ![Volcano](screenshots/volcano.png) | ![Mine Crossing](screenshots/mine.png) |

**A world that reacts.** Jet blast throws loose crates and barrels around and kicks up dust. Thrusters scorch the ground and blacken props and other cars. Crystals shatter and grow back, fuel barrels explode in chain reactions, and lamps swing on their chains. Smoke trails hang in the air and swirl in the vortices your car leaves behind. Each thruster spits a mushroom of fire when it lights, and its flame bends in the wind. Cars dent and scratch where they actually hit something.

## Under the hood

- A single `index.html` with plain JavaScript and the Canvas 2D API. No framework, no libraries, no build step.
- A fixed-step rigid-body simulation at 240 Hz: thrust, heat, drag, gravity, collisions against the terrain and between cars.
- The world is drawn into a small low-resolution buffer and scaled up by whole pixels, so everything stays crisp pixel art.
- Every sound (thrusters, explosions, countdown, engine coughs) is synthesised live with the Web Audio API. There are no audio files.
- The effect quality adjusts itself: on a slow machine the game gradually turns off the costliest effects to keep the frame rate up.
- Best laps are saved in the browser's `localStorage`.
- The pixel art (cars, pilots, tracks, props, explosions) was generated with [PixelLab](https://www.pixellab.ai/). The game was written together with [Claude Code](https://claude.com/claude-code).

## Running it locally

Clone the repo and open `index.html` in a browser. It works straight from disk (`file://`), because the pixel art is embedded in `assets.js` as data URIs.

If you change anything in `assets/`, rebuild that file (plain Python 3, no dependencies):

```sh
python3 make_assets.py
```

`CLAUDE.md` has a detailed tour of the code: the physics, the tracks, the lap counting, the rendering and the effects.

## License

[MIT](LICENSE): free to play, copy, modify and share.

---

<sub>🇨🇿 **Česky:** Tryskoauta jsou závodní hra z boku, ve které auta nemají kola, jen dvě raketové trysky, které míříš myší do všech stran. Šest tratí, čtyři soupeři, přehřívání motorů, láva a zkratky, k tomu Zkouška pilota s devíti úkoly. Hraj přímo v prohlížeči: [jrajsky.github.io/tryskoauta](https://jrajsky.github.io/tryskoauta/).</sub>
