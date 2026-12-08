# Car Configurator: 3D night-highway showcase

A real-time 3D car showcase in the browser: four sports cars drive in live traffic on a highway at
blue hour, and you can jump between them or open up the GT-R to look inside.

![The Corvette C8 in traffic, with the car switcher on the right](docs/screenshot.jpg)

## What it does

- **Four real 3D models on one highway.** Nissan GT-R, Mazda MX-5, Chevrolet Corvette C8 and
  Ford Mustang GT drive in the same traffic as about a dozen other vehicles.
- **Switch cars without a cut.** Pick another car on the right: the camera glides down the road
  to it, the new car accelerates and overtakes the one you were following, and the overtaken car
  eases off and moves over.
- **Inspect the GT-R.** Six systems (engine, cabin, wheels, chassis, fuel tank, lights), each on a
  dashboard tell-tale button. Time slows down, the camera moves in and callouts explain the part.
  The lights view flashes the high beams, blinks the indicators and pulses the brake lights.
- **Engine sound per car.** A synthesised engine with each car's cylinder count, gear ratios and
  redline: the V8s rumble, the MX-5 revs.

## Run it

Needs [Node.js](https://nodejs.org) 20 or newer.

```bash
cd v2-realistic
npm install
npm run dev
```

Then open the address it prints (http://127.0.0.1:5174).
The first, stylized version runs the same way from `v1-stylized/` (port 5173).

## How it works

- **Traffic:** every vehicle follows the Intelligent Driver Model (car-following) and MOBIL
  (lane changes with safety and incentive checks, keep-right rule). Cars signal, re-check, then
  change lanes on a smooth quintic path.
- **Hand-over between cars:** the car you follow is the reference frame. Switching shifts the
  whole world by the distance between the two cars and moves the camera by the same amount, so the
  glide is seamless. The new car gets a short "sprint" (higher target speed and acceleration), and
  the overtaken car yields.
- **Models:** glTF files are auto-oriented, scaled to the real length and grounded; wheel meshes are
  grouped into spinning pivots and lamp materials are wired to brakes and indicators.
- **Look:** procedural blue-hour sky (clouds, stars, moon, mountain ridges, city glow), wet asphalt
  with blurred reflections, bloom, depth of field and adaptive resolution.

## Project structure

| Folder | What it is |
|---|---|
| [`v2-realistic/`](v2-realistic/) | The main version, with the real 3D models. See its [README](v2-realistic/README.md) for details. |
| [`v1-stylized/`](v1-stylized/) | The first version: a procedural, stylized GT-R in simpler traffic. |
| [`docs/`](docs/) | Screenshot for this page. |

## Tech

React, TypeScript, Vite, Three.js with react-three-fiber and drei, postprocessing, Zustand,
Framer Motion, Tailwind CSS and the Web Audio API.

## License and credits

The 3D car models are by their authors under Creative Commons licences; full credits are in
[`v2-realistic/README.md`](v2-realistic/README.md#3d-models-and-licences) and in the app's
"© MODELS" panel. The GT-R model is **CC BY-NC-SA 4.0**, so this project may only be used for
non-commercial purposes.

Concept showcase. Not affiliated with or endorsed by Nissan, Mazda, Chevrolet or Ford; trademarks
belong to their owners.
