# Car Configurator: stylized version (v1)

The first version of the showcase: a fully procedural, stylized Nissan GT-R on a twilight highway,
built without any external 3D model. Kept for comparison with the [realistic version](../v2-realistic/).

## Run it

```bash
npm install
npm run dev      # http://127.0.0.1:5173
npm run build    # production build in dist/
```

| Input | Action |
|---|---|
| Hover the car, dock buttons (bottom) or `1`–`6` | Inspect a system in slow motion |
| `Esc` | Back to the highway |
| Engine audio (top) | Sound on/off |
| Reserve build (top right) | Reservation drawer |

## What's in it

- A GT-R generated entirely in code: body, wheels, engine, cabin, chassis and fuel tank.
- Six inspectable systems with slow motion, camera moves and callouts.
- Twilight highway with simple traffic, light gantries and a city skyline.
- Synthesised V6 engine sound with gear changes.

## Project structure

| Path | What it is |
|---|---|
| `src/components/GTRModel.tsx`, `src/components/car/` | The procedural GT-R and its systems |
| `src/components/Traffic.tsx` | Traffic |
| `src/components/Scene.tsx`, `src/components/HighwayEnvironment.tsx` | Scene, lighting, highway |
| `src/components/hud/` | Interface |
| `src/data/carSpecs.ts` | Text and numbers for the inspection callouts |

## Tech

React, TypeScript, Vite, Three.js with react-three-fiber and drei, postprocessing, Zustand,
Framer Motion, Tailwind CSS and the Web Audio API.

Concept showcase. Not affiliated with or endorsed by Nissan.
