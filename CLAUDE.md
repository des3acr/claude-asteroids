# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running

Asteroids clone in plain HTML5 Canvas. No dependencies, build step, linter, or tests.

Open `index.html` directly, or serve it with `npx serve .` and visit `http://localhost:3000`. Verify changes by playing in the browser.

## Constraints and conventions

- No frameworks, bundler, or dependencies. `game.js` is loaded as a classic script (not a module) so the game works from `file://`.
- UI text, code comments, and the README are in Spanish.

## Architecture

All game logic lives in `game.js`.

- **Loop:** `loop` calls `update(dt)` then `draw()`. `dt` is in seconds and capped at 0.05. Ship `DRAG` is applied once per frame, not scaled by `dt`, so ship handling varies with refresh rate.
- **State:** module-level globals (`ship`, `bullets`, `asteroids`, `particles`, `score`, `lives`, `level`, `state`), all reset by `initGame`. `state` is `'playing'`, `'dead'` (respawn delay), or `'gameover'`. `update` returns early for the last two, so each decides which entities keep moving.
- **Entities:** classes with `update(dt)`, `draw()`, and a `dead` flag. Dead entities are filtered out after updates and again after collisions. Asteroid fragments are collected separately and appended after the bullet loop.
- **Input:** `keys` holds held keys. `pressed(code)` consumes a one-shot press, used for firing and restarting.
- **World:** fixed 800×600 (`W`/`H`, duplicated in the canvas attributes in `index.html`). Ship, bullets, and asteroids wrap at the edges; particles do not. Collision distance (`dist`) ignores wrapping.
- **Asteroid tuning:** `RADII`, `SPEEDS`, and `POINTS` are parallel arrays indexed by size 1–3 (index 0 unused).
