<p align="left">
  <img src="./icon.png" width="76" height="76" alt="V8 Acoustic Engine Simulator icon" style="border-radius:18px;" />
</p>

# V8 Acoustic Engine Simulator

A single-file, physics-based V8 engine sound simulator driven by your phone's accelerometer while driving—or by an interactive virtual G-force joystick on desktop.

**Live Demo:** https://hayden2018.github.io/v8-engine-simulator/

> This is a **human-designed, AI-implemented** project.

## Highlights

- **8-Cylinder Acoustic DSP (`AudioWorklet`)** — Synthesizes individual cylinder firing pulses across separate left/right exhaust banks, header resonance, load-dependent intake roar, exhaust pops/burbles on lift-off, and starter-motor ignition.
- **3 V8 Profiles** — 5.0L Cross-Plane Muscle, 4.0L Hot-V Biturbo (with spool & blow-off flutter), and 4.5L Flat-Plane Exotic (8,500 RPM redline).
- **Any Car, Any Mount Angle** — 3D gravity calibration with a 360° vehicle-front direction dial works flat, tilted on a charging pad, sideways, or upright—just calibrate while stopped on level ground.
- **Physics-Bounded Powertrain** — 6-speed auto/manual transmission with rev-matched downshifts, aerodynamic drag ceiling, and an ignition-cut rev limiter that handles sustained or impossible joystick inputs realistically.
- **Zero Dependencies** — Entire application lives in a single self-contained [`index.html`](./index.html).

## Quick Start

- **In a Car (Mobile):** Open the [live HTTPS link](https://hayden2018.github.io/v8-engine-simulator/) on your phone (or tap *Add to Home Screen*), mount the phone, tap **Calibrate** while stopped on level ground to set the vehicle front direction, then tap **Start Engine**.
- **On Desktop:** Open the link (or open `index.html` directly) in **Virtual Stick** mode—drag the G-force pad or use `W`/`A`/`S`/`D`, `Space` to rev-blip, and `Q`/`E` to shift gears.
