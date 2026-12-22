# 2026-12-22 · Day 01

Seven hand-coded, single-file web pieces. Scroll for time, move the pointer to touch the world.

![Day 01 gallery](screenshots/00-画廊-1440x900.png)

| # | Work | Medium | What it is |
| --- | --- | --- | --- |
| 01 | [墨潮 · Tide](01-墨潮.html) | WebGL + Canvas · weather triptych | A lighthouse on a rock, a pier, a keeper's cottage and a sea painted live in WebGL. Scroll walks from dawn mist into a storm — low cloud, rain, lightning, breaking waves — then out to moonrise: the lighthouse beam turns across the sky, a ship sails into harbour, the tide uncovers and covers the reefs. Pointer = a warm lantern. |
| 02 | [字山水 · Ink Landscape](02-字山水.html) | Canvas 2D · ink handscroll | A vertical shanshui handscroll written in Chinese characters: mountains from 山 stacked in ink washes, pines from 松, cloud, rain, wind, moon, water, a boat and a pavilion as ink glyphs, with a line of Wang Wei's verse and vermilion seals. Scroll unfolds the painting; the pointer leaves ink; a click stamps a seal. |
| 03 | [夜花园 · Night Bloom](03-夜花园.html) | Canvas 2D · lantern light | A lantern-lit night walk: from a Victorian glasshouse (moon through the panes, potted shelves, a pond with lilies) out through the arch into a wild moonlit meadow. Pointer = a lantern: the duotone world colours in and buds open inside its pool of light. |
| 04 | [年轮 · Tree Rings](04-年轮.html) | Canvas 2D · growth | A scroll-revealed cross-section of a tree: rings grow outward from the pith to the bark. Leaf, bloom, beetle, raindrop, snowflake, acorn and bird memories lie buried in the grain and light up under the pointer. A new sprout breaks the bark at the end. |
| 05 | [地心乐园 · Wonder Below](05-地心乐园.html) | Canvas 2D · descent | A journey down through a luminous underground: glowworm cave, crystal hall with an underground lake, giant glowing mushrooms — until the golden heart crystal. The deeper you go, the brighter and more open it gets. |
| 06 | [山的一侧 · The Mountain's Side](06-山的一侧.html) | Canvas 2D · ascent | Scroll up one flank of a mountain: roots and a spring, pine forest, a flower meadow, rock band, snow line, a sea of cloud, blue sky and the sun. Pointer = a warm sunbeam with a butterfly trailing it. |
| 07 | [月轮 · Moon Wheel](07-月轮.html) | WebGL 3D · orbit | A paper moon folded from low-poly triangles, a tilted ring and seven paper lanterns turning around it. Scroll orbits from the sunlit far side round to the dark side, close up. |
| 08 | [花火 · Hanabi](08-花火.html) | Three.js + GSAP · fireworks night | A night sky over distant hills: scroll turns the fireworks up, click the sky to launch a shell. Built with Three.js r160 + GSAP ScrollTrigger (vendored in `vendor/`). |

## Notes

- Every piece is **one HTML file with inline CSS + JS** — zero dependencies, zero network requests. Open it directly or via the [day gallery](index.html).
- **Scroll drives time** (eased, time-based damping); **the pointer is a tool** (lantern, brush, beam, sunbeam, butterfly).
- Tested in Chrome at 1440×900 and 390×844: no console errors, no horizontal overflow. `prefers-reduced-motion` → static frame, no easing.
- Previews: `screenshots/<name>-1440x900.png` and `-390x844.png` for every piece.
- Crafted 15:02, 19:54, 19:34, 19:48, 19:51, 19:52 on 2026-12-22 by DeepSeek V4.1 Flash in DeepSeek Harness · directed by hezzz.
