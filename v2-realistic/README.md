# Car Configurator: realistic version (v2)

The main version of the showcase: real 3D models of four cars in live highway traffic, seamless
camera hand-over between them, and an inspectable GT-R.

![The Corvette C8 in traffic](../docs/screenshot.jpg)

## Run it

```bash
npm install
npm run dev      # http://127.0.0.1:5174
npm run build    # production build in dist/
```

| Input | Action |
|---|---|
| Car list (right) | Follow another car: the camera glides over and that car overtakes |
| Tell-tale buttons (bottom) or `1`–`6` | Inspect a GT-R system in slow motion |
| `Esc` | Back to the highway |
| Engine audio (top) | Sound on/off |
| © MODELS (bottom right) | Model credits |

## Four cars on one highway

The GT-R, MX-5 (ND), Corvette C8 and Mustang GT all drive in the same traffic model (IDM + MOBIL).
The car list shows how far each one is from the car you follow (+ means ahead).

When you switch cars:
1. The world re-centres on the new car, and the camera glides along the same road to it (no cut).
2. If the new car is out of view (far ahead, or behind the camera), it is placed unseen in a free
   lane about 20–30 m behind the car you were following.
3. The new car accelerates and overtakes. The overtaken car eases off and moves right, and slower
   traffic makes way.

The top bar, title, stats, gear and engine sound (cylinders, gear ratios) always belong to the
active car. System inspection (the tell-tale dock and keys 1–6) is for the GT-R.

## What's in it

| Area | Details |
|---|---|
| Traffic | Intelligent Driver Model for car-following and MOBIL for lane changes (safety and incentive checks, keep-right, courtesy). Every car signals, re-checks, then changes lane on a minimum-jerk (quintic) path. Brake lights follow real deceleration; faster cars arrive from behind. |
| Traffic cars | Proper car cross-sections (sills, flanks, shoulder line, tapered glasshouse, roof curve), cut-out wheel arches, tyre tread, spoked rims, mirrors, number plates, wrap-around lamps, trucks with trailers. |
| GT-R | Indicators (front, mirror repeaters, rear), brake lights and third brake light, headlight flash, pitch under braking and acceleration, metallic flake under the clear coat, real shadows. |
| Lights view | Front: two high-beam flashes, then the indicator. Rear: two brake pulses, the indicator, then a held brake (in real time, not slowed down). |
| Environment | Procedural blue hour: clouds, stars, moon, hazy mountain ridges and city glow; the same sky drives the reflections. Skyscrapers with blinking aviation lights. Rain-soaked asphalt with blurred reflections and puddles. |
| Post-processing | Depth of field and ambient occlusion in close-ups, subtle film grain, speed-dependent field of view, a follow camera with inertia. |
| Sound | Engine harmonics per cylinder count, gearbox from each car's ratios (rpm from speed), turbo spool and blow-off, shift cuts, tyre roar, wind rising with speed², stereo whoosh when passing. |
| Performance | A performance monitor first lowers resolution, then turns off the reflective road and AO. |

## Project structure

| Path | What it is |
|---|---|
| `src/data/cars.ts` | The four cars: model file, size, engine, gear ratios, colours, credits |
| `src/components/Traffic.tsx` | Traffic simulation (IDM + MOBIL) and the car hand-over / overtake |
| `src/components/Scene.tsx` | Canvas, lighting, camera director, post-processing |
| `src/components/HighwayEnvironment.tsx` | Road, barriers, gantries, skyline |
| `src/components/GTRModel.tsx`, `src/components/car/` | The inspectable GT-R and its procedural systems |
| `src/components/HeroCars.tsx` | The other three cars (glTF models) |
| `src/components/hud/` | Interface: top bar, car list, tell-tale dock, callouts, credits |
| `src/three/` | Model loader, sky shader, materials, procedural textures and geometry |
| `src/audio/EngineAudio.ts` | Engine synthesiser |
| `public/models/` | The glTF car models |

To add a car, put its model in `public/models/` and add an entry to `src/data/cars.ts`
(size, engine, gear ratios, licence).

## 3D models and licences

| Car | Model | Author | Licence | Obtained from |
|---|---|---|---|---|
| GT-R | [2013 Nissan GT-R Black Edition Coupe](https://sketchfab.com/3d-models/2013-nissan-gt-r-black-edition-coupe-60666625029a461b93d202fe9512a389) | [Ddiaz Design](https://sketchfab.com/ddiaz-design) | [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) | github.com/kunalshigam/nissan-gtr-story |
| MX-5 | [2016 Mazda MX-5 Miata](https://sketchfab.com/3d-models/2016-mazda-mx-5-miata-922ff6fec90340ed8cf5aabe38dd1ad2) | [Galaxy Car Showroom](https://sketchfab.com/adrianaflak09) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | github.com/damon-croxton/car-configurator |
| C8 | [2019 Chevrolet Corvette C8 Stingray](https://sketchfab.com/3d-models/2019-chevrolet-corvette-c8-stingray-790c40ccff6843eab0b7b4bd18421ff8) | [Hari](https://sketchfab.com/Hari31) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | github.com/zymantas-dev/corvette-c8-threejs-exp |
| Mustang | [Mustang_GT 2018](https://sketchfab.com/3d-models/mustang-gt-2018-dd4365565b6b4e0ea6c06a1ca4113e3e) | [Demonic Arts](https://sketchfab.com/Jesterz86) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | github.com/maxfcraft/maxs-mustang |

Changes made to the models: scaled to real size, centred, wheels grouped into spinning pivots, lamp
materials driven by the brakes and indicators. Because the GT-R model is non-commercial (NC-SA),
this showcase may only be used for non-commercial purposes. In the app, "© MODELS" (bottom right)
shows the credits.

## The GT-R model and the inspection views

The GT-R uses the real model together with procedural internals:

1. The model lives at `public/models/gtr.glb` (glTF binary; Draco and meshopt compression work).
2. Its orientation comes from `rotateY` in `src/data/cars.ts` (180° for the current file). It can
   be overridden with `public/models/gtr.json`, for example
   `{ "rotateY": 90, "flip": false, "scale": 1, "y": 0 }`.

The model is aligned automatically (4.71 m long, centred on the wheelbase). Its own wheels are
hidden because the procedural wheels spin and steer. The bonnet (a node named `hood`/`bonnet`)
opens and turns transparent in X-ray mode. The engine, cabin, chassis and fuel tank are the
procedural versions.

Concept showcase. Not affiliated with or endorsed by Nissan, Mazda, Chevrolet or Ford.
