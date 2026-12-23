# Vendored libraries

Vendored libraries used by the library-powered pieces: `08-花火.html` (Three.js + GSAP), `09-沙丘.html` / `15-钟摆波.html` (Three.js), `10-沙漏.html` (Three.js + GSAP), `12-纸牌屋.html` (Matter.js + GSAP), `13-织机.html` / `14-胶片.html` (GSAP + ScrollTrigger).

- `cards/matter.min.js` — Matter.js 0.20.0 · MIT (see `cards/README.md`)

| File | Project | Version | License |
| --- | --- | --- | --- |
| `three.module.min.js` | [Three.js](https://threejs.org) | r160 (minified build) | MIT (header kept in file) |
| `gsap.min.js` | [GSAP](https://gsap.com) | 3.12.5 | GreenSock standard no-charge license — see <https://gsap.com/licensing/> |
| `ScrollTrigger.min.js` | GSAP ScrollTrigger | 3.12.5 | same as GSAP |

Loaded by relative path from the page (`./vendor/...`), so it works offline and on GitHub Pages.
