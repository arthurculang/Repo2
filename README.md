# Fractal Sculptor

Single-file web app that generates alien, fractal, organic 3D sculptures
intended for metal DMLS/SLM 3D printing. Runs on iPhone Safari, no build step.

## Use

Open `index.html` in any modern browser. Or push to GitHub and let the
`Deploy to GitHub Pages` workflow publish it — then open the Pages URL.

- **New Creature** — rolls a new seed and fresh random slider values.
- **Sliders** — recursion depth, branch angle, taper, ring count/size, symmetry, etc.
- **Download STL** — exports a binary STL named `fractal-<seed>.stl`.
- **Reset** — returns sliders to defaults.

## Mechanical connectivity

All branches, joints, spikes, and polyhedral accents are part of one merged
mesh — every part is solidly connected to every other.

Rings are placed only on segments where geometric conditions are met for
**mechanical capture**: the ring's inner hole is smaller than both the
parent joint on one side and the outward spread of child branches on the
other. The ring passes around the branch without touching it and cannot
slide off. In metal powder-bed printing (DMLS/SLM) the loose powder
supports the ring during the build, so a captured ring prints in-place as
a freely-rotating interlocked component.

## Version

Bump `VERSION` near the top of the `<script type="module">` block in
`index.html` on every commit — it appears at the bottom of the control panel.
