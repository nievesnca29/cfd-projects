# CFD Simulation of Phytosanitary Spray Dispersion from a UAV

**Course:** Multiphase Flows — MSc in Computational Fluid Dynamics  
**Institution:** Universitat Politècnica de València (UPV)  
**Date:** June 2026  
**Authors:** Nieves Castellanos Arnáez, Julio Gómez San Juan and Samuel Laguna Kalínina

## Visual overview

![Conceptual schematic of UAV rotor downwash and phytosanitary spray dispersion](images/uav-downwash-spray-schematic.svg)

The schematic is an explanatory illustration of the reported CFD set-up, not a screenshot of the solver results.

## Overview

This project investigates the dispersion of phytosanitary spray released beneath an agricultural UAV, focusing on the interaction between rotor-induced downwash and the trajectories and breakup of liquid droplets.

A two-stage CFD methodology is used:

1. An isolated rotor simulation provides aerodynamic performance coefficients.
2. The rotor effect is introduced into the full domain through a virtual-disk model, while the spray is tracked using an Eulerian–Lagrangian approach.

The study examines how secondary droplet breakup and injection velocity affect spray penetration, lateral dispersion and droplet-size evolution.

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

## Mesh sensitivity

The mesh study compares the Sauter Mean Diameter (SMD) and maximum radial spray dispersion.

| Mesh | Cells | SMD (µm) | Radial dispersion (m) |
|---|---:|---:|---:|
| Coarse | 382,216 | 52.4 | 1.95 |
| Medium (baseline) | 681,991 | 48.1 | 1.85 |
| Fine | 2,627,232 | 47.3 | 1.82 |

The reported difference between the medium and fine meshes is 1.6%, supporting the selection of the medium mesh as a compromise between accuracy and computational cost.

## Mesh sensitivity results

![Mesh sensitivity study: SMD and radial dispersion](images/mesh-sensitivity.svg)

## Main results

- The virtual-disk model reproduces the rotor downwash and its evolution towards the ground. The report identifies strong deceleration near the ground, where the flow transitions into a radial wall jet.
- Without secondary breakup, the 200 µm droplets retain their initial diameter and follow comparatively concentrated trajectories.
- Activating the Reitz–Diwakar model reduces droplet size and increases the time available for the downwash to deflect droplets laterally.
- The injection-velocity study (10, 20 and 30 m/s) shows that initial velocity affects spray morphology and breakup kinetics. In the reported cases, the 10 m/s injection experiences stronger relative aerodynamic shear and earlier breakup than the 30 m/s case.
- The report recommends 20 m/s as a compromise between vertical penetration and lateral spray dispersion for the conditions studied.

## Scope and limitations

This repository entry currently documents the project methodology, computational setup and results. The native simulation case, mesh files, solver setup files and post-processing scripts are not included.

The work was developed as a team assignment. All contributors are credited above.

## Reference

Gómez San Juan, J., Castellanos Arnáez, N. and Laguna Kalínina, S. (2026). *CFD Simulation of phytosanitary spray dispersion from a UAV*. MSc in Computational Fluid Dynamics, Universitat Politècnica de València, Multiphase Flows.
