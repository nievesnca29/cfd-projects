# CFD Simulation of Phytosanitary Spray Dispersion from a UAV

**Course:** Multiphase Flows — MSc in Computational Fluid Dynamics  
**Institution:** Universitat Politècnica de València (UPV)  
**Date:** June 2026  
**Authors:** Nieves Castellanos Arnáez, Julio Gómez San Juan and Samuel Laguna Kalínina

## Project overview

This project investigates the dispersion of phytosanitary spray released beneath an agricultural UAV, focusing on the interaction between rotor-induced downwash and the trajectories and breakup of liquid droplets.

A two-stage CFD methodology is used:

1. An isolated rotor simulation provides aerodynamic performance coefficients.
2. The rotor effect is introduced into the full domain through a virtual-disk model, while the spray is tracked using an Eulerian–Lagrangian approach.

The study examines how secondary droplet breakup and injection velocity affect spray penetration, lateral dispersion and droplet-size evolution.

## Visual overview

The following schematic is an explanatory illustration of the reported configuration; it is **not** a solver screenshot.

![Conceptual UAV downwash and spray schematic](images/uav-downwash-spray-schematic.svg)

## Computational domain and mesh

### Computational domain

![Computational domain from the original report](images/01-computational-domain.jpg)

### Mesh configurations

The following images are the original mesh figures extracted from the report.

| Coarse mesh | Baseline mesh | Fine mesh |
|---|---|---|
| ![Coarse mesh](images/02-mesh-coarse.jpg) | ![Baseline mesh](images/03-mesh-baseline.jpg) | ![Fine mesh](images/04-mesh-fine.jpg) |

## Modelling approach

### Continuous phase
- Airflow modelled with RANS and the **k–ε turbulence model**.
- Rotor-induced flow represented using a **virtual-disk approach**, informed by an isolated MRF rotor simulation.
- One-way coupling: airflow influences droplet motion, while droplet momentum feedback on the continuous phase is neglected.

### Dispersed phase
- Lagrangian tracking of liquid droplets.
- Schiller–Naumann drag model.
- Reitz–Diwakar secondary breakup model.
- Gravity included in the particle force balance.
- Hollow-cone injector.

## Rotor performance and downwash

![MRF rotor performance curve from the report](images/05-mrf-motor-performance.jpg)

![Converged downwash velocity field from the report](images/06-downwash-velocity-field.jpg)

![Axial velocity profiles from the report](images/07-axial-velocity-profiles.jpg)

## Spray dispersion results

### Without secondary breakup

The following snapshots show the spray evolution for the case without secondary breakup.

| Initial snapshot | Intermediate snapshot | Later snapshot |
|---|---|---|
| ![Spray without breakup, initial](images/08-spray-no-breakup-t001.jpg) | ![Spray without breakup, intermediate](images/09-spray-no-breakup-t033.jpg) | ![Spray without breakup, later](images/10-spray-no-breakup-t066.jpg) |

### Effect of secondary breakup

![Spray comparison with secondary breakup](images/11-spray-breakup-comparison.jpg)

![Detailed spray breakup comparison](images/12-spray-breakup-comparison-detail.jpg)

### Effect of injection velocity

The report compares injection velocities of 10, 20 and 30 m/s.

| 10 m/s | 20 m/s | 30 m/s |
|---|---|---|
| ![Injection velocity 10 m/s](images/13-injection-velocity-10ms.jpg) | ![Injection velocity 20 m/s](images/14-injection-velocity-20ms.jpg) | ![Injection velocity 30 m/s](images/15-injection-velocity-30ms.jpg) |

## Droplet statistics and mesh sensitivity

![Droplet particle diameter scatter](images/16-droplet-particle-diameter-scatter.jpg)

![Parcel penetration depth](images/17-parcel-penetration-depth.jpg)

![Sauter Mean Diameter](images/18-sauter-mean-diameter.jpg)

The mesh study compares Sauter Mean Diameter (SMD) and maximum radial spray dispersion.

| Mesh | Cells | SMD (µm) | Radial dispersion (m) |
|---|---:|---:|---:|
| Coarse | 382,216 | 52.4 | 1.95 |
| Medium (baseline) | 681,991 | 48.1 | 1.85 |
| Fine | 2,627,232 | 47.3 | 1.82 |

The reported difference between the medium and fine meshes is 1.6%, supporting the selection of the medium mesh as a compromise between accuracy and computational cost.

![Mesh sensitivity chart](images/mesh-sensitivity.svg)

## Computational setup

| Parameter | Value |
|---|---:|
| Rotor diameter | 0.432 m (17 in) |
| UAV hovering height | 2.2 m |
| Baseline injection velocity | 20 m/s |
| Injection velocities studied | 10, 20 and 30 m/s |
| Baseline mesh | 681,991 polyhedral cells |
| Fine mesh | 2,627,232 cells |
| Coarse mesh | 382,216 cells |
| Time step | 0.0001 s |
| Prism layers at ground | 4 |

The computational domain uses a longitudinal symmetry plane to reduce computational cost. Mesh refinements are concentrated around the virtual disk, spray region and ground-impact area.

## Main findings reported

- The virtual-disk model reproduces the rotor downwash and its evolution towards the ground. The report identifies strong deceleration near the ground, where the flow transitions into a radial wall jet.
- Without secondary breakup, the 200 µm droplets retain their initial diameter and show comparatively concentrated trajectories.
- Activating the Reitz–Diwakar model reduces droplet size and increases the time available for the downwash to deflect droplets laterally.
- Injection velocity affects spray morphology and breakup kinetics. The report compares 10, 20 and 30 m/s cases.
- The report recommends 20 m/s as a compromise between vertical penetration and lateral spray dispersion for the conditions studied.

## Repository contents

- `images/` — original report figures extracted for portfolio display, plus clearly identified explanatory SVG illustrations.
- `report/Final_Multiphase.pdf` — original course report.

The native simulation case, mesh files, solver setup files and post-processing scripts are not included in the supplied report/package.

The work was developed as a team assignment. All contributors are credited above.

## Reference

Gómez San Juan, J., Castellanos Arnáez, N. and Laguna Kalínina, S. (2026). *CFD Simulation of phytosanitary spray dispersion from a UAV*. MSc in Computational Fluid Dynamics, Universitat Politècnica de València, Multiphase Flows.
