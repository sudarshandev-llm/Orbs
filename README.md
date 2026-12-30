# Orbs

Nine pure-CSS photoreal animated orbs (4 states, zero dependencies, no canvas or shaders) for AI assistant interfaces.

**Live Demo:** _Not deployed (open `index.html` locally or enable GitHub Pages)._

---

## Screenshots

<p align="center">
  <img src="assets/preview.png" alt="Nine orbs: glass sphere, neon gyro, wire globe, grain, grain glow, metal torus, sonar ripple, dust field and aurora marble" width="920">
</p>

| Glass Sphere | Neon Gyro | Wire Globe |
| :---: | :---: | :---: |
| ![Glass Sphere](assets/previews/sphere.png) | ![Neon Gyro](assets/previews/gyro.png) | ![Wire Globe](assets/previews/globe.png) |

---

## Features

- **Nine Material Variants**: Glass sphere (`sphere`), neon gyro (`gyro`), wire globe (`globe`), grain, grain glow, metal torus, sonar ripple, dust field, and aurora marble.
- **Zero Dependencies**: Built with pure CSS lighting (key light, bounce light, fresnel rim, horizon reflection, contact shadow) — no `<canvas>`, WebGL shaders, or raster images at runtime.
- **Custom Element API**: Drop in `<assistant-orb variant="sphere" state="listening" size="168" hue="265"></assistant-orb>` after loading `orb.js`.
- **Interactive Gallery**: Browse all variants in `index.html` or individual pages inside `orbs/`.

## Tech Stack

- HTML5, CSS3, Vanilla JavaScript (Web Component), JSON (`orbs.json`)

## System Architecture

```mermaid
flowchart LR
    DATA[orbs.json Metadata] --> GALLERY[index.html Gallery]
    JS[orb.js Custom Element] --> DOM[Shadow / Scoped CSS Layers]
    CSS[orb.css Material & State Styles] --> DOM
```

## Getting Started

```bash
npm run dev
# or serve root with any static HTTP server
```

Build and preview helpers defined in `package.json`:

```bash
npm run build
npm run shots
```

## What I Learned

_To be added by Sudarshan Hadmode._

## Credits

Created by Sudarshan Hadmode.

## License

Licensed under the [MIT License](LICENSE).
