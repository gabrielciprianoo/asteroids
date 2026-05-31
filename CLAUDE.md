# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running

No build step. Open `index.html` directly or serve locally:

```bash
npx serve .
# then open http://localhost:3000
```

## Architecture

Single-file game (`game.js`) using raw HTML5 Canvas. No frameworks, no bundler, no dependencies.

**Canvas:** 800×600, fixed. `ctx` is the global 2D context.

**Game loop:** `requestAnimationFrame` → `loop(ts)` → `update(dt)` + `draw()`. `dt` capped at 50ms to prevent tunneling on tab focus.

**Input:** `keys` map tracks held keys; `justPressed` map tracks single-frame presses (consumed on read via `pressed(code)`).

**Entities — all follow the same pattern:**
- `Bullet` — fired from ship nose, wraps canvas edges, dies after TTL.
- `Asteroid(x, y, size)` — sizes 1–3, irregular polygon via random vertices. `split()` returns two size-1 children (or nothing at size 1).
- `Ship` — toroidal movement, invincibility timer on respawn, thrust flame drawn randomly per frame.
- `Particle` — explosion sparks, fade by `ttl/life` alpha.

**Dead-flag GC:** entities set `this.dead = true`; arrays are filtered each frame.

**Game state machine:** `state` ∈ `'playing' | 'dead' | 'gameover'`. `'dead'` = ship destroyed, 2s respawn timer; `'gameover'` = no lives left.

**Constants:**
- `RADII[size]`, `SPEEDS[size]`, `POINTS[size]` — indexed 1–3 (index 0 unused).
- Ship: `ROT=3.5 rad/s`, `THRUST=260 px/s²`, `DRAG=0.987/frame`.
- Bullet: `SPEED=520 px/s`, `TTL=1.1s`.

**Collision:** circle–circle via `dist()`. Ship hitbox uses `a.radius * 0.82` shrink factor for fairness. Bullet–asteroid collision also checks `b.dead` to prevent multi-hits in same frame.
