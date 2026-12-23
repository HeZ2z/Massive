# 2026-12-23 · Day 02

Five pieces about materials and hands: porcelain and gold, a hanging mobile, rain on a window, a wood type block, a dew-covered web. Scroll for time, move the pointer, click things.

![Day 02 gallery](screenshots/00-画廊-1440x900.png)

| # | Work | Medium | What it is |
| --- | --- | --- | --- |
| 01 | [金缮 · Kintsugi](01-金缮.html) | Canvas 2D · gold mended porcelain | A celadon tea bowl seen from above on dark linen. Scroll cracks it from a single impact, lets the shards loosen, then closes the gaps as gold lacquer flows back along every seam. Pointer = a warm pool of light and drifting gold dust; click strikes a golden ripple. |
| 02 | [平衡 · Mobile](02-平衡.html) | Three.js · kinetic sculpture | A Calder-like hanging mobile in a cream gallery: black, vermilion, cobalt, ochre and cream shapes strung on thin rods above a painted sun. Scroll orbits it, pointer speed raises a wind that sets every arm swinging on its own spring, click is a strong gust; the shadows stay on the wall. |
| 03 | [雨窗 · Rain on Glass](03-雨窗.html) | Canvas 2D · rain, fog and bokeh | A late-night window: the city outside dissolves into bokeh. Scroll brings the rain on harder; beads swell and slide, leaving clear trails through the mist. Pointer wipes a warm patch of glass; click sends a ripple through the drops. |
| 04 | [活字 · Letterpress](04-活字.html) | Canvas 2D · letterpress sequence | A wood type block carved with a reversed 永 sits in a press bed. Scroll inks it with the brayer, lays the sheet, rolls the steel cylinder across and lifts the printed poster; then the pointer is a raking light across the debossed letter. Click presses once more. |
| 05 | [晨网 · Dew Web](05-晨网.html) | Canvas 2D · dew on an orb web | An orb web strung between grass blades at dawn. Scroll carries the night sky to a rising sun; every dew bead lights up. Pointer plucks the silk, click twangs the whole web and knocks a few drops loose; a small spider walks out from the hub as day breaks. |

## Notes

- Five single-file pages, no network requests. Four are vanilla Canvas 2D. **02 平衡** uses Three.js r160: the vendored `vendor/three.module.min.js` is embedded in the page as text and imported from a Blob URL, so it runs on GitHub Pages and also straight from disk (`file://`), unlike a plain ESM import. `vendor/` also carries gsap / ScrollTrigger / matter for reference (unused by Day 02).
- **Scroll drives time** (eased with time-based damping); **the pointer is a tool**: a warm light and gold dust (01), a wind (02), a finger wiping fog (03), a raking light on the impression (04), a pluck of silk (05). **Click** = golden ripple / gust / knock on glass / another press / a twang of the web. Space or Enter does the same.
- Tested in Chrome via Playwright at 1440×900 and 390×844: console errors 0, no horizontal overflow; every page was scrubbed from 0 → 1 and the pointer / click reactions were exercised. Previews: `screenshots/<name>-1440x900.png` and `screenshots/<name>-390x844.png`.
- `prefers-reduced-motion`: no easing and no ambient animation; scroll still steps through the states.
- Crafted 15:20, 15:36, 15:49, 15:59, 16:14 on 2026-12-23 by DeepSeek V4.1 Flash in DeepSeek Harness · directed by hezzz.

← [Day 01 · 2026-12-22](../2026-12-22/README.md) · [day gallery](index.html) · [all days](../../index.html)