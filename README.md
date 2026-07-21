# BEAMLINE

Interactive 3D beam deflection and stress calculator, built as a
single-page web app.

**Live demo:** https://alniyazyermekov-glitch.github.io/beamline/

## What it does
- Computes deflection, shear, and bending moment for four standard
  beam/load cases (cantilever or simply supported, point or
  distributed load) using Euler-Bernoulli beam theory
- Renders the deformed shape in 3D with a stress colormap, using
  either pure bending stress or the von Mises criterion (which
  accounts for transverse shear near supports)
- Animates the load ramping from zero to full to visualize how
  stress develops
- Exports a formatted PDF calculation sheet

## Tech
Vanilla JS, Three.js for 3D rendering, jsPDF for report export —
no build step, single HTML file.
![screenshot](image_2026-07-21_13-32-00.png)
