# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Tryskoauta (formerly Raketoauta; the `raketoauta-*` localStorage keys are copied to `tryskoauta-*` once at load, see the migration above `SAVE_KEY`; the artifact slug keeps its old UUID): a single-page, side-view racing game. The cars have mouse-aimed 360° rocket thrusters instead of wheels, and gravity pulls them down, like Moonlander. There is no build system, package manager, test suite, linter or git repo. The UI text is Czech and the code comments are English.

The game is a static page. `index.html` holds the HTML, CSS and one big `<script>` of about 3,400 lines. `assets.js` is generated from `assets/*.png`.

## Commands

- **Run:** open `index.html` in a browser. It also works from `file://`, because the pixel art is embedded as data URIs.
- **After adding or changing anything in `assets/`:** run `python3 make_assets.py`. It repacks every `assets/*.png` into `assets.js` as `window.ASSETS = {name: dataURI}`, keyed by file stem. Never edit `assets.js` by hand. It is about 590 KB of generated base64.
- **Publish:** the game is published as an artifact. Republish `index.html` and `assets.js` together, using `publish_files` on the existing slug. Do not create a new artifact. The slug, the draft history and the design decisions the user has confirmed are in the project memory (`tryskoauta-game.md`). Read that file before changing the design.
- **Pixel art:** it comes from the user's PixelLab account (see the memory note `pixellab-access.md`). Generated textures often have a 1–8 px border frame. Crop it before tiling.

There is no test runner. For automated checks, load the page with `window.__manual = true` set first. That stops the `requestAnimationFrame` loop, so a script can call `window.__game.frame(now)` and `__game.simStep()` itself. `window.__freeze` makes `dt` 0. `window.__game` exposes `cars`, `state`, `setup(track, mode)`, `aiControl`, `crash(i)`, `T`, `test` and other internals. Throwaway verification scripts (for example the pilot-test autopilot) are kept outside the project and are not shipped.

## Architecture

The whole game is one IIFE-scoped script, split into banner-commented sections (`// ===== name`). Grep for `^// =====` to see them in order: setup, geometry helpers, tracks, cars, game state, sound, particles, air, physics, loose props, laps, pilot test, computer drivers, input, results, camera, pixel art assets, drawing helpers, loop.

### Rendering model

- The game draws into a small offscreen buffer (`buf`, `BW`×`BH`). The buffer is scaled to the canvas by an integer factor `K` without smoothing, so everything stays pixel art. `K` comes from the window height. One art pixel is `S = 2` world pixels.
- World units are "world pixels". The camera is `cam`. Convert with `((x - cam.x) / S + BW / 2) * K`.
- `prerender(t)` bakes a track's terrain, background and decor into canvases once per race setup (`setupRace`). `render(now)` composites per frame.
- `loadAssets()` decodes `window.ASSETS` into `IMG`. `buildSprites()` then derives the working sprites in `SPR` (car sprites and wreck sprites, the ghost tint, explosion frames, and the alpha bounding boxes in `SPR.decorBox`). A new decor sprite must be added to the list in `buildSprites` or it gets no bounding box.

### Physics

- The loop in `frameBody` runs a fixed timestep of `1/240 s` (`STEP`) through `simStep()` and `physStep()`. Thrust, heat, overheating, drag, gyro levelling and lava lift are all in `physStep`. The tunable constants are in the `P` object and the `LAVA_*` constants, and the in-game tuning panel (`T` key) edits `P` live.
- Cars are rigid bodies with a few collision points in car space (`PTS`, with pod friction for the thruster pods).
- **Walls** are flat arrays of segments (`ax, ay, bx, by, nx, ny`, with the normal pointing into free space) behind a uniform-grid collider from `makeCollider`. Tunnel tracks use `buildTunnel`, which offsets the centerline into an inner and an outer wall. `makeCapsCollider` is the alternative collider.
- **Trackside objects:** each track has its own decor list (`FLOOR_DECOR`/`CEIL_DECOR` for the cave, `VOLC_*`, `ICE_*`, `MINE_*`, `GROUND_DECOR`, `DESERT_DECOR`; repeats in a list make a thing more common). What an entry becomes depends on which table names it: nothing → painted into the terrain (`STATIC_MAT` says what it is made of for charring); `PROPS` → loose rigid body; `BREAKS` → rooted, shatters at `BREAK_SPEED` and regrows after `REGROW`; `SWING` → hangs and swings (`GLOWS` gives it a light); `SMASH` → **one-time**: rooted, destroyed when a car hits it faster than 120 (`smash`), never regrows within a race (`setupProps` rebuilds them for the next one). `SMASH` flags: `boom` (explosive: `blast` shoves cars and loose props and sets off neighbours through `fuse`), `scare` (bats, penguins: scatter when a car comes close at any speed), `hang` (hangs from the ceiling), `snd` and `pals` (sound and debris colours). A new decor sprite must be named in `NEW_DECOR` (or the list in `buildSprites`) to get its bounding box. Decor stands off the beacons and the start flag (`prerender`).
- **Particles, smoke haze, scorch marks and the air flow field with vortices are purely visual.** They must never feed back into physics. Loose props (`setupProps`, the "loose props" section) are physics objects. Jet blast and car hits move them.
- Charring (embers, small flames, soot on the ground, props and cars) is cosmetic too: `char` on props and cars, `burnFx`, `charOverlay`.
- **Automatic effects quality** (`QUALITY`, `adaptFx`, `setQuality`, in the particles section): five levels; when the frame rate averaged over one-second windows drops below ~48 fps the game steps down one level, cutting heat shimmer, then air streaks (wisps), cave dust motes and smoke lines, and scaling particle counts (`FX`) and the vortex cap (`Q.vort`). With a steady 57+ fps it steps back up; a step up that fails doubles that level's wait. The level and waits persist in `localStorage` (`tryskoauta-quality`), and the tuning panel (T) shows the level and fps. A new costly effect should get a flag in `QUALITY`.
- Smoke lines (`trails`) are cached in world-fixed 128 px tiles (`hazeTiles`, redrawn every `HAZE_REDRAW` s while visible); only the newest 0.25 s is stamped live each frame. As a line ages it widens (`HAZE_SPREAD`, radius ~ sqrt of age) and thins (`HAZE_THIN`); `hazeStamp` spaces wider stamps further apart and compensates their alpha, so the cost stays flat. `HAZE_PAD` must exceed the largest stamp radius.
- Do not change the raw thrust constant `P.thrust` casually. It is tuned for balance against the rivals, the tracks and the pilot-test tasks.

### Tracks

- `TRACKS` holds `cave`, `outdoor`, `volcano`, `ice`, `mine`, `desert` and `test` (the pilot-test hangar). `outdoor` and `desert` are the open-air tracks (no tunnel walls): a ground polygon `t.top`/`t.ground`, solid polygons (`t.island` or `t.mesas`), an invisible ceiling, and a centerline that only the AI and the lap progress follow. In `desert` the centerline must stay about 250 px clear of every solid, because the AI does not avoid obstacles; `t.bounds` sets the prerender size. Each track is built once at load by its own `buildX()`.
- Tunnel tracks start from a closed list of control points `[x, y, width]`. `centerline()` smooths them with Catmull-Rom into the dense `T.C` array and also builds the tangents, the normals, the checkpoint indices `T.CHK` (`NCP = 8`) and the bounding box. Lap progress (`updateProgress`, `trackIdx`) is measured as an index along `T.C`.
- **Reverse direction:** the menu row "Směr" sets `reverse`. `setupRace` calls `orientTrack(T, reverse)`, which swaps `T.C`, `T.TAN`, `T.NRM`, `T.sIdx` and `T.CHK` for a cached reversed copy (originals in `t.fwd`, copy in `t.bwd`). Walls, collider (the caps collider keeps its own forward `C`) and decor stay put. The start line moves back `GRID_BACK` indices so the grid keeps its spot. Never cache `t.C` or `t.gate` results across `setupRace`, and key records and ghosts with `recKey()`, not `trackKey`. The pilot test is never reversed.
- Decor (`FLOOR_DECOR`, `CEIL_DECOR`, and so on) is chosen with the deterministic `rng(seed)` helper, so tracks are the same on every load.
- Track-specific hazards: lava zones (`lavaAt`, `hazardAt`), falling icicles (`updateIcicles`), and the mine track whose tunnel crosses itself. That is why `trackIdx` searches near the previous index first and only falls back to `nearestCenter`.
- **Shortcuts:** `addShortcuts(t, defs)` gives a track side branches (`t.shortcuts`, forward geometry, one centerline each, leaving the main line at index `a` and rejoining at `b > a`, no wrapping through index 0 and clear of the start line in both directions). Existing ones: `cave` (Komín), `volcano` (Průduch), `ice` (Trhlina), `mine` (Šachta). They only pay off in tunnel tracks: in open air a player need not follow the centerline anyway, so `outdoor` and `desert` have none. The tunnel tracks cut the passage through the rock with `carveShortcuts` (called from `buildTunnel`), the mine adds the strokes to its caps collider. `orientTrack` also builds `t.alts` (the routes in the current direction, `makeAlt`) and `t.beacons` (per direction). Progress stays one index along the main line: `trackIdx` also searches the shortcut and answers with the main index at the same fraction of the way (`al.map`), so laps, checkpoints and standings need nothing else; a checkpoint that falls inside a shortcut gets its own gate on it (`al.gates`). A shortcut has a **draft** (`FLOW_*`, `c.flowAlt`, `c.flow`, applied in `physStep`): air that carries cars along it in the direction of the race and centres them, because climbing a shaft with thrust alone is limited by overheating and is no faster than the long way. The AI chooses per lap whether to take it (`altPlan`, `skill.cut`, default 0.5; a car that the draft carries in follows it; a respawn gives it up for the lap) and `aiAim` aims it along the chosen route. `wallQuery` has `spikeQuery` for sharp tips of rock pointing into free space, which the cut passages create (without it a phantom wall stuck cars in front of the tip).
- To add a track, build it, then add it to `TRACKS`, `CUP_TRACKS` and `TRACK_NAMES`. Add the menu button and a `thumb_<key>.png` in `index.html`'s `#trackSel` (the `#trackSel` grid is `repeat(4, 1fr)`) and, for an open track, a sky/strip/palette branch (`buildSky`, `drawBackground`, `prerender`, `DUST_PAL`, `HAZE_COL`).

### Game flow

- `state` is `menu | countdown | race | done | pause`. `mode` is `race`, `trial` (with a ghost), `cup` (the championship) or `test` (the timed "Zkouška pilota" with 9 tasks, in `buildTest`, `setupTest` and `updateTest`).
- AI rivals are described in `RIVALS` and driven by `aiControl`. `risk` controls how often a driver ignores the heat limit.
- Records and ghosts are saved in `localStorage` under the key `tryskoauta-v1`.
- Input covers the mouse with pointer lock (Esc releases it and pauses the game) and touch controls for tablets (`#touchUi`, `isTouch`). Both set `player.thrustDir` and `player.wantThrust` in `frameBody`.
- Sound is fully synthesised (`SND`, in the sound section). No audio files exist.
- The version label in the menu markup reads "draft N: …". Update it when shipping a new iteration.
