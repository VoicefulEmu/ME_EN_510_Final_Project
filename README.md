# ME EN 510 Final Project

This repository contains the final-project materials for ME EN 510, Compressible Fluids, focused on estimating the drag caused by surface excrescences on a rocket airframe and quantifying the resulting loss of apogee.

## Repository Contents

### `initial_calcs.ipynb`

A Jupyter notebook containing the initial compressible-flow calculations for a rocket's protrusions and cavities. It evaluates:

- Rail-button drag
- Screw-head drag
- Drag for both primary and secondary cavity geometries
- Total estimated excrescence drag
- Detached normal-shock pressure changes
- Prandtl-Meyer expansion behavior
- Pressure recovery at aft steps

The notebook uses a freestream Mach number of `1.7`, an ambient absolute static pressure of `79.406 kPa`, and a specific-heat ratio of `1.4`. The calculations use NumPy and SciPy.

### `byu_rocketry_excrescence_drag_apogee_analyzer.html`

A standalone browser-based engineering analyzer for the BYU Rocketry project. It combines several modeling approaches and provides interactive plots, uncertainty analysis, and technical documentation.

The HTML tool includes:

- Clean OpenRocket flight baseline and `.ork` file import
- Excrescence inventory for rail buttons, screws, holes, cavities, and body steps
- Report-style 2D drag estimates
- Refined 3D and boundary-layer drag estimates
- Maximum-Q drag breakdowns
- Flight-trajectory and cumulative apogee-loss estimates
- Monte Carlo uncertainty analysis with 1,000 trials
- Sensitivity and apogee-loss probability plots
- References and an appendix documenting the governing equations and assumptions

## Running the Materials

### Jupyter Notebook

Install the notebook dependencies and launch Jupyter:

```bash
python -m pip install jupyter numpy scipy
jupyter notebook initial_calcs.ipynb
```

### HTML Analyzer

Open `byu_rocketry_excrescence_drag_apogee_analyzer.html` directly in a modern web browser. No server or build step is required.
