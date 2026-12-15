# ABYSS — Below the Light

A scroll-driven ocean descent through five zones to a nominal 10,935 m. This independent implementation uses native WebGL2 shaders, GPU fish simulation, interactive sonar, and procedural Web Audio. An animated SVG fallback is available when WebGL2 is unavailable or too slow.

## Design reference
Inspired by [Kayala Durga Eswar's ABYSS project](https://github.com/KayalaDurgaEswar/abyss-3d-website), its published screenshots, and the author's [recreation prompt](https://github.com/KayalaDurgaEswar/abyss-3d-website/blob/main/PROMPT.md). This is an independent implementation, not a redistribution of that repository's source.

## Run locally
Serve `public` with `python -m http.server 5173 --directory public`, then open http://localhost:5173.

- `?lite=1`: animated fallback without WebGL.
- `?c=4.99`: jump to the final encounter.
- `?fish=1024`: request 1,048,576 GPU fish on capable hardware; adaptive quality can reduce this count.

## Deployment
Production: https://abyss-ocean-dive.onrender.com/ — Render static site, publishing `public` from `main`. Vercel static configuration is also included.

## Verification and limitations
JavaScript syntax, simulated scroll-to-depth mapping and lightweight loader logic have been checked. The graphics engine differs from the reference's Three.js/GSAP/Lenis implementation; browser shader compilation, live visual equivalence, input feel and 60 FPS performance require real GPU/browser testing. Measurements are illustrative; the final creature is fictional.
