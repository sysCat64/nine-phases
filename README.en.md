# Nine Phases — 九つの相

[日本語](README.md) | English

Generative art in three.js: one swarm of particles rearranges itself into nine forms, from the quantum to the fourth dimension.

**[View the work](https://syscat64.github.io/nine-phases/?lang=en)**

[![All nine scenes](docs/preview.jpg)](https://syscat64.github.io/nine-phases/?lang=en)

## The nine scenes

| Phase | What it draws | When you tap |
|---|---|---|
| Quantum | The electron cloud of hydrogen, 3d and 4f orbitals superposed | An observation collapses the cloud to a point |
| Light | White light split by a diffraction grating | A single wavefront runs through |
| Sound | Chladni figures | The tone changes |
| Life | Petals born at the golden angle (about 137.5°) | The angle slips to 135° and the flower falls into eight arms |
| Chaos | A path of the Lorenz equations | 256 lights leave from almost the same spot |
| Space | Gravitational waves from a pair of stars | A ripple spreads |
| Gravity | A black hole and its accretion disk | A clump of gas falls in |
| Time | A bundle of stellar world lines | Time reverses |
| Dimension | The Hopf fibration of the sphere in four dimensions | A great turn through the fourth dimension |

"Notes", at the top right of the screen, says what is calculated and what is staging.

## Running it

Open `index.html` in a browser. There is no build step. three.js and the fonts load from a CDN, so you need an internet connection.

Add `#quantum` `#light` `#sound` `#life` `#chaos` `#space` `#gravity` `#time` or `#dimension` to the URL to start at that scene.

The button at the top right switches between Japanese and English. `?lang=ja` and `?lang=en` also work, and combine with a scene: `?lang=en#life`.

## Controls

| Input | Action |
|---|---|
| Drag | Look around |
| Wheel, pinch | Move closer or away |
| Tap, Space | The scene responds |
| ← → | Change scene |
| M | Sound on or off |
| Esc | Leave "Art only" |

## How it works

- **Particles**: up to 170,000, or 90,000 on small screens. A vertex shader computes position and colour for every scene and blends between them. Slower devices automatically draw fewer.
- **Audio**: synthesised live with the Web Audio API. No recordings. It is on by default and, because of browser rules, starts the first time you touch the page.
- **Structure**: a single file, `index.html`, with three.js pinned to 0.170.0.

## Credits

Made by [@sysCat64](https://github.com/sysCat64) and Claude.
