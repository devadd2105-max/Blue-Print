# Blue-Print: Interactive Car Engineering Lab

An interactive 3D automotive engineering lab that runs in the browser. Explore a complete see-through luxury saloon and follow how it works: from turning the key, through combustion and the gearbox, to steering, braking and suspension.

**Live site:** https://devadd2105-max.github.io/Blue-Print/

## Features

- **Full vehicle.** An original luxury-saloon design with a see-through body: engine, gearbox, rear-wheel drive, steering, brakes, suspension, cooling, exhaust, fuel system and interior. Press **Body** to see it all at once.
- **Kinematic four-cylinder engine.** Every moving part is driven by one crank angle. Piston height comes from the crank-slider equation `y = r·cosθ + √(l² − r²·sin²θ)`. The con-rods stay attached to their pins, and the DOHC camshafts turn at exactly half crank speed. The firing order is 1-3-4-2.
- **Time scrubber.** Play, pause, reverse, change speed, or drag the crank angle from 0° to 720°.
- **Fourteen-stage journey.** Ignition, Cranking, Intake, Compression, Power, Exhaust, Transmission, Motion, Fuel delivery, Cooling, Exhaust & emissions, Steering, Braking and Suspension. Each has an explanation, a hands-on task, highlighted parts and a knowledge check. The later stages have live calculations:
  - **Steering:** true Ackermann geometry; inside and outside wheel angles, rack travel and turning circle.
  - **Braking:** pedal force → booster → master cylinder → line pressure (Pascal) → clamping force → deceleration, ABS limit and stopping distance.
  - **Suspension:** damped body response after a bump (healthy vs worn dampers), with a live plot.
  - **Cooling:** thermostat-controlled warm-up and radiator flow.
  - **Fuel and exhaust:** pump priming, rail pressure and injector timing; oxygen-sensor signals.
- **Fault diagnosis lab.** Seven cases: weak battery, cylinder-3 misfire, slipping clutch, failed fuel pump, stuck thermostat, rear brake-circuit leak and worn dampers.
- **Exploration tools.** X-ray, exploded view, see-through body and click-to-inspect info for about 90 components.
- **XP and ranks.** Points for correct answers on the first try, saved in your browser.

## Accuracy statement

This is a **conceptual reference vehicle**: an original design, not any real manufacturer's car. Its parameters are illustrative but consistent with each other:

| Parameter | Value |
|---|---|
| Bore × stroke | 80 × 86 mm (≈1.73 L) |
| Con-rod length | 140 mm |
| Compression ratio | 10:1 |
| Valve timing | Intake 10° BTDC → 40° ABDC · Exhaust 40° BBDC → 10° ATDC; DOHC cams at half crank speed (18:36 sprockets) |
| Ignition | Spark 15° BTDC at idle (illustrative), firing order 1-3-4-2 |
| Gear ratios | 3.6 / 2.1 / 1.4 / 1.0 (direct drive) / 0.8, final drive 3.9 (10:39); every pair built from tooth counts that give these ratios exactly |
| Body | Length ≈ 5.4 m, width 1.95 m (2.16 m with mirrors), height ≈ 1.5 m, ground clearance 145 mm, right-hand drive |
| Chassis | Wheelbase 3.1 m, track 1.5 m, tyres 630 mm |
| Steering | Rack and pinion, 15:1 overall, ≈2.8 turns lock to lock, Ackermann geometry, ≈12.6 m turning circle |
| Brakes | 4:1 pedal, ≈3× vacuum booster, 22 mm master cylinder, 57 mm front / 38 mm rear single-piston calipers, front/rear split circuits, assumed 2,000 kg mass |
| Suspension | MacPherson struts at the front, coil-sprung live rear axle with trailing links and Panhard rod; 1.2 Hz body frequency, damping ratio 0.3 |
| Cooling | Thermostat opens 88 °C, fully open ≈100 °C, fan above 100 °C, 1.1 bar cap |
| Fuel | Saddle tank under the rear seat, in-tank pump, 3.5 bar returnless port injection |

The motion follows real mechanical relationships, and the steering, braking and suspension figures come from standard engineering formulas. The shapes are simplified. The fault-lab readings are teaching scenarios, not data from real vehicles.

## Run it

Open `index.html` in a modern browser. There is no build step. Three.js r160 loads from jsDelivr.

## Roadmap

1. ✅ Working engine and Ignition → Motion journey
2. ✅ Full vehicle: suspension, steering, brakes, cooling, exhaust, fuel and interior
3. Diesel, hybrid and EV powertrains
4. Motorsport module (F1 power unit)
