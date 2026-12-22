# Molecular Dynamics Equilibration of Hen Egg-White Lysozyme

This repository documents the preparation, energy minimization, and short molecular-dynamics equilibration of hen egg-white lysozyme (PDB: **1AKI**). The system was prepared through CHARMM-GUI and SimLab workflows and simulated with GROMACS.

## Project objective

The goal was to practice and document a reproducible MD workflow, compare system-preparation routes, and evaluate whether key thermodynamic observables approached their target values during equilibration.

## Workflow

1. Prepared and solvated the protein system.
2. Performed steepest-descent energy minimization.
3. Ran a 100 ps NVT equilibration at 300 K.
4. Ran a 200 ps NPT equilibration at 300 K and 1 bar.
5. Examined temperature, pressure, density, and volume over time.

The analyzed SimLab-built system contained **19,029 atoms**.

## Selected results

- Final 50 ps NVT temperature: **299.92 K**
- Final 50 ps NPT temperature: **300.33 K**
- Final 50 ps NPT density: **1050.05 kg/m³**
- Final 50 ps NPT volume: **186.43 nm³**
- Final 50 ps NPT pressure: **−33.31 bar**, with substantial fluctuations

Temperature, density, and volume approached stable ranges during this short run. Pressure remained noisy, as is common for small systems and short sampling windows. These results support approximate thermodynamic stabilization, but they do **not** demonstrate complete conformational equilibration or production-level convergence.

## Figures

### Temperature

![Temperature versus time](figures/Temperature_vs_Time_SimLab.png)

### Pressure

![Pressure versus time](figures/Pressure_vs_Time_SimLab.png)

### NPT density and volume

![NPT density and volume](figures/NPT_Density_and_Volume_SimLab.png)

## Repository contents

- `protocols/` — GROMACS minimization, NVT, and NPT parameter files
- `data/` — extracted observables and the analysis summary
- `figures/` — selected plots used to assess equilibration

Large binary trajectories, checkpoints, run-input binaries, duplicated force-field directories, and machine-specific files are intentionally excluded.

## Software and methods

- CHARMM-GUI for one system-preparation workflow
- SimLab for the comparison workflow
- GROMACS for minimization and equilibration
- CHARMM36-family parameters and explicit water
- Particle Mesh Ewald electrostatics
- V-rescale temperature coupling
- C-rescale isotropic pressure coupling during NPT

Exact settings are provided in `protocols/`.

## Scope

This repository is an educational computational portfolio project. The simulations were run by the repository author; analysis and documentation were produced from the completed outputs. No claims of production-scale sampling or biological inference are made.

## License

No license is currently granted. All rights are reserved unless a license is added later. Third-party software, structures, and force-field resources remain subject to their respective terms.
