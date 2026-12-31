<div align="center">

<a href="https://mahfujulkarim.tech/walton-hq-3d" target="_blank">
  <img src="./assets/walton_hq_3d_github_banner.jpg" width="100%" alt="Walton Hi-Tech Industries PLC. — 3D HQ Digital Twin Banner" />
</a>

<h1>Walton HQ 3D Digital Twin</h1>
<p><strong>Interactive 3D Headquarters Campus Map &amp; Real-Time Multi-Floor Machinery Cutaway</strong><br/>
Chandra, Kaliakoir, Gazipur, Bangladesh &bull; <code>24.04127° N, 90.23639° E</code></p>

<p>
  <a href="https://mahfujulkarim.tech/walton-hq-3d" target="_blank"><img src="https://img.shields.io/badge/Live_App_(Primary)-mahfujulkarim.tech%2Fwalton--hq--3d-253289?style=for-the-badge&logo=vercel&logoColor=white" alt="Live App on mahfujulkarim.tech" /></a>
  <a href="https://mahfuj735.github.io/walton-hq-3d-digital-twin/" target="_blank"><img src="https://img.shields.io/badge/GitHub_Pages_Mirror-Live_Demo-E01A27?style=for-the-badge&logo=githubpages&logoColor=white" alt="GitHub Pages Live Mirror" /></a>
</p>

<p>
  <img src="https://img.shields.io/badge/Buildings_Mapped-69_Real_OSM_Footprints-0284C7?style=flat-square" alt="69 Real Buildings" />
  <img src="https://img.shields.io/badge/Flagship_Plants-12_Color--Coded_Units-253289?style=flat-square" alt="12 Flagship Plants" />
  <img src="https://img.shields.io/badge/Campus_Area-9.6M%2B_Sq._Ft.-059669?style=flat-square" alt="9.6M+ Sq Ft" />
  <img src="https://img.shields.io/badge/Engine-MapLibre_GL_%2B_3D_Canvas-0F172A?style=flat-square" alt="MapLibre GL + 3D Canvas" />
  <img src="https://img.shields.io/badge/Architecture-Zero--Backend_Single_HTML-16A34A?style=flat-square" alt="Zero Backend" />
</p>

</div>

---

## Live Deployments

| Environment | Live URL | Purpose |
| :--- | :--- | :--- |
| **Primary Production (Custom Domain)** | **[https://mahfujulkarim.tech/walton-hq-3d](https://mahfujulkarim.tech/walton-hq-3d)** | Flagship Vercel edge deployment under `mahfujulkarim.tech` |
| **GitHub Pages Mirror** | **[https://mahfuj735.github.io/walton-hq-3d-digital-twin/](https://mahfuj735.github.io/walton-hq-3d-digital-twin/)** | Direct GitHub Pages live deployment from this repository |

---

## Overview

The **Walton HQ 3D Digital Twin** is a self-contained, zero-backend interactive 3D web application visualizing **Walton Hi-Tech Industries PLC. Headquarters** at Chandra, Kaliakoir, Gazipur, Bangladesh.

It combines **69 real OpenStreetMap building footprints** and official North/South campus perimeter geometry with a custom **60 FPS True-3D Projected HTML5 Canvas Interior Cutaway Engine**—allowing executives, engineers, visitors, and international OEM/ODM partners to explore both the full 3D satellite campus and animated floor-by-floor manufacturing lines inside every building.

---

## Key Capabilities

- **69 Real 3D Mapped Buildings & Campus Boundaries:** Authentic OSM footprints extruded in 3D over Esri World Imagery Satellite, Vector 3D, and Night 3D map modes, complete with official North & South campus perimeter overlays.
- **12 Color-Coded Flagship Plants & R&I Facilities:** Live hover tooltips, instant search by plant/floor/machinery (e.g., `SMT`, `SWQA`, `CNC`, `RF`, `Compressor`), category filters, and glowing gold 3D floor-slice highlighting directly on the outdoor map.
- **Level 2 True-3D Building Interior & Animated Machinery Cutaway:**
  - Switch seamlessly between **Exploded Floors**, **Stacked Cutaway**, and **Isolate Active Floor** modes with **X-Ray Glass** walls and 360° orbit/zoom.
  - **9 custom animated 3D machinery archetypes:** SMT Pick-and-Place (`smt`), Robotics Assembly (`robot_line`), CNC Machining (`cnc`), Injection/Stamping Press (`press_mold`), Foundry Furnace (`furnace`), RF Shield & Call-Box Labs (`rf_lab`), Environmental/Aging Chambers (`chamber`), Automated Warehouse (`warehouse`), and R&I / SWQA Engineering Labs (`office_lab`).
- **Cinematic 6.3s Keynote Branding Intro:** Custom HTML5 Canvas motion graphics featuring 110 constellation particles, dual Walton Blue/Red light-beam collision flare, PCB circuit data pulses, counter-rotating holographic rings, 3D logo materialize, and live KPI count-ups—seamlessly transitioning into an aerial campus fly-in.
- **Direct Google Maps Integration:** Always-accessible **View on Google Maps** quick link for the HQ campus and dynamic per-building GPS coordinate deep-links inside the Building Inspector.
- **Local Floor & Machinery Customization:** Built-in JSON editor with `localStorage` persistence and one-click JSON export for customizing exact internal floor and machinery assignments.
- **All-Device Fluid Responsiveness & Touch Support:** Adaptive viewport sizing (`clamp()`, `100dvh`, safe-area insets) with a mobile slide-in Campus Explorer drawer, expandable Inspector bottom sheet, overlap-free top HUD, and native 1-finger orbit / 2-finger pinch-to-zoom controls on the 3D Interior Cutaway across phones, tablets, laptops, and ultrawide monitors.

---

## Flagship Campus Units Highlighted

| Campus Plant / Complex | Zone | Footprint | Key Operations & Labs |
| :--- | :---: | :---: | :--- |
| **Walton Computer and Mobile** | South | 12,052 m² (5F) | High-Speed SMT/PCBA, Smartphone & Laptop Assembly, **3F SWQA / RF Shield & Reliability Labs**, 4F Mobile & Computer R&I |
| **Mold & Die / Injection Complex** | South | 20,321 m² (3F) | Precision CNC Mold Manufacturing, Injection Molding & Stamping |
| **Walton Compressor Plant** | South | 19,466 m² (3F) | Robotic Compressor Machining, Winding & Helium Leak Testing |
| **AC & Appliance Plant** | North | 18,617 m² (3F) | HVAC Fin/Coil Pressing, Brazing & Psychrometric Chambers |
| **Refrigerator HQ Plant** | North | 18,160 m² (4F) | Thermoforming, Polyurethane Foaming & Automated Assembly |
| **Packaging & Logistics Hub** | East | 12,553 m² (2F) | High-Bay Finished Goods Warehousing & Export Dispatch |
| **Elevator & Electrical Plant** | South | 11,871 m² (2F) | Elevator Fabrication, Control Panels & Electrical Production |
| **Metal / Glass & C5 Utility** | North | 11,108 m² (2F) | Tempered Glass Lines, Sheet-Metal Fabrication & Campus Utilities |
| **Automatic Foundry** | North | 3,289 m² (2F) | Induction Furnaces & Automated Castings |
| **NUSDAT-UTS Accredited Labs & Medical** | North | 3,136 m² (3F) | ISO/IEC 17025 Testing Laboratories & 24/7 Campus Medical Center |
| **Corporate HQ & Display Center** | North | 1,885 m² (3F) | Executive Administration, Flagship Product Gallery & Partner Suites |
| **Micro-Tech Building No. 2** | East | 591 m² (2F) | Electronics IQC Labs & ESD Staging |

---

## Tech Stack

- **3D Geospatial Engine:** [MapLibre GL JS v4.7.1](https://maplibre.org/) + OpenFreeMap Liberty Vector Tiles + Esri World Imagery Satellite Tiles
- **Interior 3D Cutaway Engine:** Custom zero-dependency True-3D Perspective Projection & Painter's-Algorithm HTML5 2D Canvas Engine (eliminates dual-WebGL context conflicts)
- **Motion Graphics Intro:** Custom HTML5 Canvas 2D particle/circuit/hologram renderer + CSS3 3D keyframe choreography
- **Campus Data:** Embedded real OpenStreetMap building footprints & campus polygons (zero runtime API keys required)

---

## Repository Structure

```text
walton-hq-3d-digital-twin/
├── index.html                              # Complete standalone 3D Digital Twin web app
├── assets/
│   ├── walton_hq_3d_github_banner.jpg      # 1280×640 GitHub Social Preview & README banner (JPG)
│   └── walton_hq_3d_github_banner.png      # 1280×640 lossless master banner (PNG)
├── .nojekyll                               # Static GitHub Pages optimization
└── README.md                               # Project documentation
```

---

## Run Locally

No build tools or dependencies required:

```bash
git clone https://github.com/mahfuj735/walton-hq-3d-digital-twin.git
cd walton-hq-3d-digital-twin
```

Simply open `index.html` in any modern browser (Chrome, Edge, Firefox, Safari) with internet access for satellite/vector map tiles.

---

## Developer

<div align="left">

**Md. Mahfujul Karim Sheikh** (`Employee ID: 70351`)  
*Assistant Senior Officer — SWQA Team, Dept. of Research & Innovation (Mobile)*  
**Walton Hi-Tech Industries PLC.**, Chandra, Kaliakoir, Gazipur, Bangladesh

<p>
  <a href="https://bio.link/mahfuj735" target="_blank"><img src="https://img.shields.io/badge/Bio_Link-bio.link%2Fmahfuj735-253289?style=for-the-badge" alt="Bio Link" /></a>
  <a href="https://mahfujulkarim.tech" target="_blank"><img src="https://img.shields.io/badge/Portfolio-mahfujulkarim.tech-0F172A?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/md-mahfujul-karim-sheikh-12b85b202/" target="_blank"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://github.com/mahfuj735" target="_blank"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
</p>

</div>
