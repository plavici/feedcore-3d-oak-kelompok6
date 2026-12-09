# FeedCore 3D — Interactive Computer Architecture & Virtual Memory Simulation

This repository contains the modular web application for **FeedCore 3D**, an interactive 3D educational simulator designed for the **Computer Organization and Architecture (12023120308)** final project — B.Sc. in Data Science, Universitas Sebelas Maret (UNS).

## Live Demo
Run the simulation directly in your browser without any installation:  
**[Launch FeedCore 3D Live Demo](https://plavici.github.io/feedcore-3d-oak-kelompok6/)**

## Directory Structure
- `index.html` — Main HTML entry point separated from inline CSS, inline JavaScript, and Base64 assets.
- `css/style.css` — Tailwind CSS v4.3.5 stylesheet and custom UI rules (`btn-3d`, `panel-3d`, `custom-scroll`).
- `js/app.bundle.js` — Core JavaScript application bundle (React + Three.js) with asset references mapped to `./assets/aistudio/`.
- `assets/aistudio/` — Extracted PNG visual assets (`image_b5d40768.png`, `image_2a157044.png`, `image_7a584ffd.png`, `image_5711ff93.png`).
- `original/FeedCore3D.html` — Standalone single-file HTML backup for quick offline execution.

## How to Run Locally (Offline)
1. Clone this repository or download it as a ZIP file:
   ```bash
   git clone https://github.com/plavici/feedcore-3d-oak-kelompok6
   ```
2. Open `index.html` (or `original/FeedCore3D.html`) directly in any modern web browser, or serve it via a local web server (e.g., `npx serve .` or `python -m http.server`).
