# ABYSS — Below the Light

A real-time, scroll-driven ocean dive through five depth zones to 10,935 m. Native WebGL2 shaders, GPU fish simulation, interactive sonar and procedural Web Audio.

## Run locally
Serve the `public` folder with `python -m http.server 5173 --directory public`, then open http://localhost:5173.

## Deploy
Import this repository into Vercel; `vercel.json` configures static hosting with no dependencies.

## Limitations
Native WebGL2 prototype rather than the original Three.js stack. Browser interaction and 60 FPS performance have not been fully verified. Requires a WebGL2-capable browser.
