# The Last Library

> *Where words go when the world falls silent.*

An interactive WebGL artwork built with Three.js — a fog-shrouded library corridor you can explore. Walk through shelves of procedural books, watch dust motes drift in warm lamplight, and read the poem that surfaces in the quiet.

## Live

https://the-last-library.vercel.app

## Controls

- **Click & drag** — orbit the camera
- **Scroll** — zoom in/out
- **Wait** — the poem fades in after a few seconds

## Stack

- [Three.js](https://threejs.org/) r170 — WebGL rendering
- [UnrealBloomPass](https://threejs.org/examples/#webgl_postprocessing_unreal_bloom) — post-processing glow
- Static HTML — no build step, zero dependencies

## Development

```bash
# Serve locally with any static file server
npx serve .
```

Open `http://localhost:3000` in a browser.

## License

MIT
