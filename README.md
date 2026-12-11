# Helios Studio — 3D Solar & Interior Simulator

[![Live Demo](https://img.shields.io/badge/Live-GitHub%20Pages-ffb85c?style=flat-square)](https://vansh10vc.github.io/helios-studio/)
[![WebGL](https://img.shields.io/badge/Engine-Three.js%20r160-0d1118?style=flat-square)](#bundled-engine--assets)
[![Offline Ready](https://img.shields.io/badge/Runtime-100%25%20Self--Contained-55703a?style=flat-square)](#getting-started)
[![License: MIT](https://img.shields.io/badge/License-MIT-aab6c5?style=flat-square)](LICENSE)

**Helios Studio** is a completely self-contained, single-file **3D architectural walkthrough and daylight/solar-path simulator** powered by **Three.js r160**. Built to inspect a dimension-led apartment layout (`Layout-Option 3`, `1 unit = 1 ft`), it lets architects, homeowners, and interior planners walk through rooms in first person, switch between three interior palettes, and measure direct sunlight penetration across any date, time of day, latitude, and compass orientation.

**[Launch 3D Studio →](https://vansh10vc.github.io/helios-studio/)**

---

## Architecture

```mermaid
flowchart TB
    UI["Glassmorphism HUD & Mobile Drawer<br/>Camera Presets · Solar Scrubber · Palette Switcher"] --> CAM["Camera Rig<br/>Dollhouse Orbit · First-Person WASD · Top-Down Floor Plan"]
    UI --> SUN["Astronomical Solar Engine<br/>Date · Local Solar Time · Latitude (22°N / 40°N / 51°N) · Bearing"]
    UI --> MAT["3 Interior Palettes<br/>Ivory & Champagne · Greige Gallery · Sandstone Retreat"]
    CAM --> SCENE["Three.js r160 Scene<br/>Layout-Option 3 Geometry · Doors · Furnishings · Curtains"]
    SUN --> SCENE
    MAT --> SCENE
    SCENE --> RAY["Room Sunlight Sampler<br/>1.5 ft Floor Grid Ray-Cast (Walls, Roof, Doors, Curtains)"]
```

---

## Key Features

- **Three Camera Modes (`M` to toggle)**:
  - **Dollhouse**: Angled 3D orbit & zoom view with roof removed (ceiling still casts accurate interior shadows).
  - **First-Person Walkthrough**: `WASD` / arrow keys (`Shift` to sprint), pointer-lock or drag-to-look, collision detection, `E` to open/close nearby doors, `R` to reset to the entrance, room quick-jump dock, and live 2D minimap.
  - **Floor Plan**: Straight overhead architectural view alongside a source drawing overlay (`Plan`).
- **Real-Time Solar & Daylight Study**:
  - Scrub **00:00–24:00 local solar time** with live **Azimuth** and **Elevation** readouts plus `Morning`, `Noon`, `Sunset`, and `Night` presets.
  - Configure **study date** (`2000–2100`), **latitude preset** (`22°N Subtropical`, `40°N Temperate`, `51°N Northern`), and **plan-top compass bearing** (`-180°` to `+180°`, default `25°` east of north).
  - **Measure sunlight in rooms**: Samples floor points on a `1.5 ft` grid against walls, ceilings, doors, furnishings, and blackout curtains to report direct-sun coverage per room.
- **Three Curated Interior Styles (`1` / `2` / `3`)**:
  - `01` **Ivory & Champagne**: Reading lounge configuration with pale oak, ivory upholstery, and champagne accents.
  - `02` **Greige Gallery**: Sculptural minimal layout with reference passage arrangement.
  - `03` **Sandstone Retreat**: Full six-seat dining arrangement with customizable dining chair selector.
- **Scene & Presentation Controls**:
  - Toggle **all furniture**, **blackout curtains**, **house lights** (`Auto at dusk`, `All on`, `All off`), **render quality** (`Fast`, `Balanced`, `High`), **exposure**, **electrical drawing & point schedule labels**, and **immersive mode (`H`)**.
  - Adaptive **Desktop** and **Mobile / Tablet** device modes with touch D-pad and slide-over drawer.

---

## Controls Cheat Sheet

| Input | Action |
| :--- | :--- |
| `W` `A` `S` `D` / `↑` `←` `↓` `→` | Walk in First-Person mode (hold `Shift` to move faster) |
| Mouse / Double-click scene | Look around (`Esc` releases pointer capture); drag to orbit in Dollhouse |
| `E` | Open or close nearby door |
| `M` | Switch between Dollhouse and Walkthrough views |
| `R` | Return to apartment entrance |
| `1` / `2` / `3` | Switch interior style palette |
| `H` | Hide / show all UI panels (immersive view) |

---

## Getting Started

### Online
Launch **[vansh10vc.github.io/helios-studio](https://vansh10vc.github.io/helios-studio/)** in any WebGL-capable desktop or mobile browser.

### Local / Offline (Zero Network Required)
All Three.js modules, procedural geometry, and textures are bundled directly inside [`index.html`](index.html):
```bash
git clone https://github.com/vansh10vc/helios-studio.git
cd helios-studio
```
Open [`index.html`](index.html) directly in Chrome, Edge, Firefox, or Safari.

---

## Bundled Engine & Assets

- **Three.js r160** (MIT License)
- **three-gpu-pathtracer 0.0.23** & **three-mesh-bvh 0.7.4** (MIT License)
- **Surface Textures (CC0)**: Adapted from Poly Haven (`marble_01`, `wood_table_001`, `rough_linen`) and ambientCG (`Marble012`)

---

## License

Project wrapper and simulator code are released under the [MIT License](LICENSE). Embedded third-party library licenses are included inside [`index.html`](index.html).
