# Heart Animation

Particle heart that assembles itself out of an SVG path and collapses back.

**Live:** https://IBkZ1.github.io/heart-animation/

## Files

| File | Deps | Notes |
|---|---|---|
| `index.html` | none | Canvas 2D + hand-written tween loop. Works offline. This is what GitHub Pages serves. |
| `threejs.html` | three.js 0.160, GSAP 3.12 (CDN) | Faithful port of the original technique: `THREE.Points` + a GSAP timeline. Needs a network connection. |

## How it works

1. `path.getTotalLength()` on a hidden `<svg>` heart — 1621 units.
2. Sample a point every `0.12` units with `getPointAtLength(i)` — 13,513 particles.
3. Jitter each one: ±15px on x/y, ±35 on z.
4. Tween every particle out of the viewBox centre (`600/2, -552/2`) to its sampled
   position — `power2.inOut`, random 2–5s duration, staggered by `i * 0.002`.
5. Yoyo the timeline, and spin slowly on y so the z spread reads as depth.

## Tweaking

- **Shape** — swap the `d` attribute on the `<path>`. Any single path works.
- **Density** — `step` (smaller = more particles, heavier).
- **Colour** — `--hot` / `--rose-dim` plus the sprite gradient stops.
- **Speed** — the `dur` range and the `i * 0.002` stagger.

Honours `prefers-reduced-motion`: the heart renders assembled and still.
