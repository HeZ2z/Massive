# Contributing

Thanks for looking! This is primarily a personal daily practice, but issues and pull requests are welcome.

## Ground rules for a piece

- **Tech is open** — vanilla single-file HTML is fine, but any front-end libraries/components/frameworks are welcome (Three.js, React, GSAP, p5.js, shaders …). If you use a build step, commit the runnable output alongside the piece. (Day 01 is vanilla by choice, not by rule.)
- **Scroll is time, pointer is a tool** — the scroll progress `p = scrollY / (scrollHeight − innerHeight)` should shape the journey; the pointer should do something that matters.
- **Be a piece, not a template** — a clear subject and point of view; no lorem, no dashboard, no landing-page copy.
- **Tested in Chrome** at 1440×900 and 390×844: no console errors, no horizontal overflow. Honour `prefers-reduced-motion`.
- **Accessible enough**: `<title>`, `canvas[role=img]` + aria-label, sensible text contrast.

## Adding a day

1. `daily-pages/<YYYY-MM-DD>/` — add `NN-name.html` pieces + `screenshots/` (1440×900 and 390×844).
2. Add a day `README.md` and `index.html`; add cards to the root `index.html` (preview, crafted time, model).
3. Mention the model that made the piece in the metadata.

## Reporting a bug

Open an issue with: the piece (file), browser + viewport, what you expected, what happened (a screenshot helps).
