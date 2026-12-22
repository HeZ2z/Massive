# Massive · Daily Pages

**A bunch of meaningless web pages — hand-coded, one file at a time. A small daily practice in procedural graphics, ink and light.**

Every day, a handful of new single-file web pages, written from scratch in code. No frameworks, no build step, no external assets — each piece is one `.html` file you can double-click and it runs.

### → **[Open the catalogue: index.html](index.html)**

The homepage is a directory of every piece, with its preview image, the time it was crafted, and the model that made it.

The catalogue is bilingual — use the **EN / 中文** switch at the top right. The choice is remembered in `localStorage`; `?lang=zh` (or `?lang=en`) also works. The page background is plain white.

![Daily Pages catalogue](daily-pages/2026-12-22/screenshots/00-画廊-1440x900.png)

---

## Day 01 · 2026-12-22

8 pieces — scroll for time, move the pointer to touch the world.

| # | Work | Medium | What it is | Crafted | Model |
| --- | --- | --- | --- | --- | --- |
| 01 | **[墨潮 · Tide](daily-pages/2026-12-22/01-墨潮.html)** | WebGL + Canvas · weather triptych | A lighthouse on a rock, a pier, a keeper's cottage and a sea painted live in WebGL. Scroll walks from dawn mist into a storm — low cloud, rain, lightning, breaking waves — then out to moonrise: the lighthouse beam turns across the sky, a ship sails into harbour, the tide uncovers and covers the reefs. Pointer = a warm lantern. | 2026-12-22 20:15 | DeepSeek V4.1 Flash |
| 02 | **[字山水 · Ink Landscape](daily-pages/2026-12-22/02-字山水.html)** | Canvas 2D · ink handscroll | A vertical shanshui handscroll written in Chinese characters: mountains from 山 stacked in ink washes, pines from 松, cloud, rain, wind, moon, water, a boat and a pavilion as ink glyphs, with a line of Wang Wei's verse and vermilion seals. Scroll unfolds the painting; the pointer leaves ink; a click stamps a seal. | 2026-12-22 20:21 | DeepSeek V4.1 Flash |
| 03 | **[夜花园 · Night Bloom](daily-pages/2026-12-22/03-夜花园.html)** | Canvas 2D · lantern light | A lantern-lit night walk: from a Victorian glasshouse (moon through the panes, potted shelves, a pond with lilies) out through the arch into a wild moonlit meadow. Pointer = a lantern: the duotone world colours in and buds open inside its pool of light. | 2026-12-22 19:54 | DeepSeek V4.1 Flash |
| 04 | **[年轮 · Tree Rings](daily-pages/2026-12-22/04-年轮.html)** | Canvas 2D · growth | A scroll-revealed cross-section of a tree: rings grow outward from the pith to the bark. Leaf, bloom, beetle, raindrop, snowflake, acorn and bird memories lie buried in the grain and light up under the pointer. A new sprout breaks the bark at the end. | 2026-12-22 19:34 | DeepSeek V4.1 Flash |
| 05 | **[地心乐园 · Wonder Below](daily-pages/2026-12-22/05-地心乐园.html)** | Canvas 2D · descent | A journey down through a luminous underground: glowworm cave, crystal hall with an underground lake, giant glowing mushrooms — until the golden heart crystal. The deeper you go, the brighter and more open it gets. | 2026-12-22 19:48 | DeepSeek V4.1 Flash |
| 06 | **[山的一侧 · The Mountain's Side](daily-pages/2026-12-22/06-山的一侧.html)** | Canvas 2D · ascent | Scroll up one flank of a mountain: roots and a spring, pine forest, a flower meadow, rock band, snow line, a sea of cloud, blue sky and the sun. Pointer = a warm sunbeam with a butterfly trailing it. | 2026-12-22 19:51 | DeepSeek V4.1 Flash |
| 07 | **[月轮 · Moon Wheel](daily-pages/2026-12-22/07-月轮.html)** | WebGL 3D · orbit | A paper moon folded from low-poly triangles, a tilted ring and seven paper lanterns turning around it. Scroll orbits from the sunlit far side round to the dark side, close up. | 2026-12-22 19:52 | DeepSeek V4.1 Flash |

**Tooling is open.** Day 01 is mostly vanilla single-file by choice — but **08 花火** is built with **Three.js r160 + GSAP 3.12 (ScrollTrigger)**, vendored in `daily-pages/2026-12-22/vendor/`. From Day 02 on any front-end library or framework is fair game. See [CONTRIBUTING.md](CONTRIBUTING.md).

Every piece is interactive:

- **01 · Tide** — scroll dawn → storm → moonrise; the beam sweeps, a ship sails in, the tide moves; the pointer is a lantern.
- **02 · Ink Landscape** — scroll unfolds a shan-shui handscroll of ink glyphs and negative space; move the pointer to leave ink, click to stamp a seal.
- **03 · Night Bloom** — carry a lantern through a moonlit glasshouse and out into a wild meadow; colour and blossoms only appear inside its light.
- **04 · Tree Rings** — scroll to grow the rings from pith to bark; buried memories (leaf, bloom, beetle, raindrop, snowflake, acorn…) glow where the pointer rests.
- **05 · Wonder Below** — descend through glowworms, crystal halls, a lake and glowing mushrooms to the golden heart of the cave.
- **06 · The Mountain's Side** — climb from roots and a spring through forest, meadow, rock, snowline and cloud to the sun; pointer is a sunbeam and a butterfly.
- **07 · Moon Wheel** — orbit a low-poly paper moon and its ring of lanterns from the lit side to the dark side.
- **08 · Hanabi** — Three.js + GSAP: scroll raises the fireworks show, click the sky to launch a shell; camera drifts, rockets rise, peonies / willows / double rings bloom.
| 08 | **[花火 · Hanabi](daily-pages/2026-12-22/08-花火.html)** | Three.js + GSAP · fireworks night | A night sky over distant hills built with Three.js and driven by GSAP ScrollTrigger. Scroll turns the evening up: shells rise, bloom and fall faster and brighter, the camera drifts in; click anywhere in the sky to launch your own shell. | 2026-12-22 21:08 | DeepSeek V4.1 Flash |

## How to view

- **Easiest:** clone/download the repo and open [`index.html`](index.html) in a browser.
- Or serve the folder:

  ```bash
  python3 -m http.server 5180
  # → http://localhost:5180/
  ```

- Or online: **https://hez2z.github.io/Massive/** (GitHub Pages).

Each piece is also just a file: open `daily-pages/2026-12-22/<name>.html` directly, no server needed.

## What makes a page

- **Tech is open.** Day 01's first seven are vanilla single-file, zero dependencies, inline CSS + JS (no libraries, no web fonts, no images) — and **08 花火** uses Three.js + GSAP, vendored locally. The brief allows **any front-end libraries, components and frameworks**: Three.js, React/R3F, GSAP, p5.js, PixiJS, D3, Matter.js, Tone.js, Lenis, shader libs, webfonts… If a build tool is used, ship the runnable output next to the piece. Whatever fits the idea.
- **Scroll is the time axis.** `p = scrollY / (scrollHeight − innerHeight)`, eased to progress with a time-based exponential damp (`cur += (goal − cur) · (1 − e^(−dt·11))`), so 60/90/120 Hz feel the same. Ambient motion runs at rest.
- **Pointer is a tool.** A lantern, a brush, a beam, a sunbeam — never just parallax.
- **Tested.** Chrome (Playwright), 1440×900 desktop + 390×844 phone: no console errors, no horizontal overflow. `prefers-reduced-motion` gets a static frame and no easing.
- **Accessible enough.** `<title>`, `canvas[role=img]` with an aria-label, semantic headings on the catalogue.

## How they were made

- **Model:** DeepSeek V4.1 Flash — every piece was written and iterated by the model inside **DeepSeek Harness** (an agentic coding environment), directed, critiqued and curated by **hezzz (HeZ2z)**.
- **Process:** concept & critique in conversation → build (lead agent + subagents) → Playwright screenshots at 1440×900 / 390×844 → visual review → revision. Each page went through several rounds.
- **Method notes:** the procedural-halftone / scroll-camera approach was studied from [dezhen.lu](https://dezhen.lu/) and documented in the sibling project **hez-home** (`docs/TEARDOWN.md`). All code, scenes and words here are original to this repository.
- **Detail:** the day's notes are in [`daily-pages/2026-12-22/README.md`](daily-pages/2026-12-22/README.md); previews live in `screenshots/` (1440×900 and 390×844 for every piece).

## Repository layout

```text
index.html                     ← the homepage / catalogue (preview · crafted time · model)
LICENSE                        MIT
CONTRIBUTING.md
daily-pages/
  2026-12-22/                  Day 01
    01-墨潮.html … 07-月轮.html  the pieces (single-file HTML)
    08-花火.html                bonus piece — Three.js + GSAP
    vendor/                    three.module.js, gsap.min.js, ScrollTrigger.min.js (licenses in vendor/README.md)
    screenshots/               1440×900 + 390×844 previews
    index.html                 day gallery
    README.md                  day notes
```

## Adding a new day

1. New folder: `daily-pages/<YYYY-MM-DD>/`.
2. Five (or more) zero-dependency single-file `.html` pieces — different subject, palette and interaction from previous days.
3. `screenshots/` with 1440×900 + 390×844 previews for each piece, a day `README.md` and day `index.html`.
4. Add the day's cards to the root `index.html` (preview, crafted time, model).

## License

Code and artwork: **MIT** © 2026 hezzz (HeZ2z) — see [LICENSE](LICENSE).
