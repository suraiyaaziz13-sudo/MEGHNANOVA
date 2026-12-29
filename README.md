# MEGHNANOVA · Meghna-Sat 1

**MEGHNANOVA** is a single-file, interactive, bilingual (**English & বাংলা**) web application and educational space situational awareness simulator centered around a sample satellite close-approach alert (`CDM-2026-884`) for **Meghna-Sat 1**.

It helps users explore how satellite operators assess collision risk, interpret space weather, and decide whether to monitor, wait for updated radar tracking, or execute an avoidance burn—alongside interactive 3D space simulations and physics calculators.

> **Disclaimer:** All orbital values, conjunction alerts, and tracked objects in this project are sample/fictional data for educational and demonstration purposes, not live telemetry.

---

## Live Demo

View the live project directly in your browser:  
**[https://meghnanova.vercel.app/](https://meghnanova.vercel.app/)**

---

## Features

- **Bilingual Interface (English & বাংলা):** Language selector on startup with instant switching from the navigation bar.
- **Interactive Earth & Orbits Globe:** Drag to rotate the 3D orthographic globe, tap any country to see its name, and scrub the slider to move **Meghna-Sat 1** along its orbit alongside sample satellites and debris.
- **Encounter Replay & Decision Support:** Adjust miss distance, radar update time, burn upload deadline, remaining fuel, burn cost (Δv), and position uncertainty (σ) to see real-time collision probability (Pc), risk level, actionable recommendations, and a live decision flowchart. Includes **Safe**, **Wait**, **Danger**, and **Meghna-Sat 1 Demo** presets.
- **13-Hour Early Warning 3D Radar:** Rotatable 3D radar view tracking sample approaching objects (`SL-16 DEB`, `Meteoroid M-7`, `Rocket part R-2`, `Asteroid A-13`) with a 24-hour time scrubber and play/pause controls.
- **Space Weather Explorer:** Adjust the geomagnetic **Kp index (0–9)** to see how solar storms increase atmospheric drag and orbital uncertainty, complete with an animated Sun–Earth magnetosphere visualization.
- **3D Mission Lab (Interactive Simulation):** Launch meteoroids (ice, rock, or iron) or a 5-object meteor shower, fire thrusters to dodge, activate shields, toggle autopilot, fold solar panels, repair the satellite, save a nickname, and toggle synthesized ambient music and sound effects.
- **3D Solar System & Rocket Launch:** Explore the 8 planets in *Easy view*, *True distances*, or *True sizes*, and trigger a countdown rocket launch with a multi-stage orbital insertion animation.
- **Science Lab & Research:** Interactive calculators for radar echo distance, orbital velocity/period, and debris kinetic energy, plus a Pc vs. distance uncertainty graph, space debris history, and tap-to-discover cards.
- **MEGHNANOVA Helper:** Built-in bilingual Q&A assistant with quick-topic chips covering collision probability, uncertainty, radar, space weather, burns, and debris.

---

## Languages & Technologies Used

- **HTML5** — Single-file structure using semantic elements, `<canvas>`, `<svg>`, `<dialog>`, `<meter>`, and `<details>`
- **CSS3** — Custom properties, responsive Grid/Flexbox layouts, keyframe animations, and 3D card tilt effects
- **JavaScript (Vanilla ES6+)** — Custom 3D canvas projections, orbital/risk calculations, Web Audio API (sound effects & procedural music), `localStorage`, and `IntersectionObserver`
- **External Libraries & Fonts (via CDN):**
  - [D3.js v7.9.0](https://d3js.org/) — Orthographic globe projection and geographic path rendering
  - [TopoJSON Client v3.1.0](https://github.com/topojson/topojson-client) — Decoding the embedded world map topology
  - [Google Fonts](https://fonts.google.com/) — `Sora` and `Hind Siliguri`

---

## How to Run

Since the entire project lives in a single `index.html` file with no build step required, you can run or view it in any of the following ways:

### 1. View Online (Recommended)
Open the live hosted version directly in your browser:  
**[https://meghnanova.vercel.app/](https://meghnanova.vercel.app/)**

### 2. Open the HTML File Directly
1. Clone or download this repository:
   ```bash
   git clone https://github.com/suraiyaaziz13-sudo/MEGHNANOVA.git
   ```
2. Open the `MEGHNANOVA` folder and double-click `index.html` (or right-click → **Open with** your web browser).

### 3. Run with VS Code Live Server Extension
1. Open the cloned `MEGHNANOVA` folder in **Visual Studio Code**.
2. Install the **Live Server** extension (by Ritwick Dey) from the VS Code Extensions marketplace if you don't already have it.
3. Right-click `index.html` and select **Open with Live Server** (or click **Go Live** in the bottom-right status bar).

> **Note:** An active internet connection is required when running locally so the browser can load D3.js, TopoJSON Client, and Google Fonts from their CDNs.

---

## Project Structure

```text
MEGHNANOVA/
├── index.html   # Complete self-contained application (HTML, CSS, JS, and embedded world TopoJSON)
└── README.md    # Project documentation
```
