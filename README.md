# Blue-Print: Ignition to Motion

An interactive 3D automotive engineering lab that runs in the browser. Start a car and follow the energy from the battery, through combustion and the gearbox, all the way to the tyres.

## Features

- **Kinematic four-cylinder engine.** Every moving part is driven by one crank angle. Piston height comes from the crank-slider equation `y = r·cosθ + √(l² − r²·sin²θ)`. The con-rods stay attached to their pins, and the DOHC camshafts turn at exactly half crank speed. The firing order is 1-3-4-2.
- **Time scrubber.** Play, pause, reverse, change speed, or drag the crank angle from 0° to 720°. You can follow one cylinder's stroke or watch all four.
- **Ignition → Motion journey.** Eight stages: Ignition, Cranking, Intake, Compression, Power, Exhaust, Transmission and Motion. Each has an objective, an explanation, a hands-on task, highlighted parts and a knowledge check.
- **Working drivetrain.** Flywheel and clutch, a 5-speed constant-mesh gearbox with layshaft and selector, a propshaft, a differential, and the wheels. Output speeds follow the gear and final-drive ratios.
- **Fault diagnosis lab.** Three cases: a weak battery, a cylinder-3 misfire and a slipping clutch. Each comes with symptoms, readings, 3D inspection and an explanation.
- **Exploration tools.** X-ray, exploded view, a blueprint body outline, and click-to-inspect info for about 40 components.
- **XP and ranks.** Points for correct answers on the first try, saved in your browser.

## Accuracy statement

This is a **conceptual reference vehicle**, not any real manufacturer's car. Its parameters are illustrative but consistent with each other:

| Parameter | Value |
|---|---|
| Bore × stroke | 80 × 86 mm (≈1.73 L) |
| Con-rod length | 140 mm |
| Compression ratio | 10:1 |
| Firing order | 1-3-4-2 |
| Valve timing | Intake 10° BTDC → 40° ABDC · Exhaust 40° BBDC → 10° ATDC; DOHC cams at half crank speed (18:36 sprockets) |
| Ignition | Spark 15° BTDC at idle (illustrative), firing order 1-3-4-2 |
| Gear ratios | 3.6 / 2.1 / 1.4 / 1.0 (direct drive) / 0.8, final drive 3.9 (10:39); every pair built from tooth counts that give these ratios exactly |
| Tyre diameter | 630 mm |

The motion follows real mechanical relationships. The shapes are simplified. The fault-lab readings are teaching scenarios, not data from real vehicles.

## Run it

Open `index.html` in a modern browser. There is no build step. Three.js r160 loads from jsDelivr.

To host it, enable GitHub Pages: **Settings → Pages → Deploy from branch → `main` / root**.

## Roadmap

1. ✅ Working engine and Ignition → Motion journey
2. Suspension, steering and brakes
3. Diesel, hybrid and EV powertrains
4. Motorsport module (F1 power unit)
