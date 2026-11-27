# Numerical Modeling & Parametric Analysis of Lead-Free LaScSe₃ Perovskite Solar Cells (SCAPS-1D)

> **Status:** Patent Pending (Application Awaiting Request for Examination) | **Simulator:** SCAPS-1D | **Absorber:** Lead-Free $\text{LaScSe}_3$

## Overview
This repository presents the numerical modeling, parametric sensitivity analysis, and optoelectronic performance optimization of lead-free lanthanum scandium selenide ($\text{LaScSe}_3$) chalcogenide perovskite solar cells using **SCAPS-1D**. While comparative datasets across multiple Hole Transport Layers ($\text{CBTS}$, $\text{CuSbS}_2$, $\text{CuSCN}$, and $\text{MoS}_2$) are included, the primary optimized architecture utilizes **$\text{CuSCN}$** within an $\text{FTO} / \text{In}_2\text{S}_3 / \text{LaScSe}_3 / \text{CuSCN}$ heterojunction configuration.

## Key Analytical Scope
- **HTL Comparative Evaluation:** Band alignment, valence band offset (VBO), and carrier extraction efficiency across $\text{CBTS}$, $\text{CuSbS}_2$, $\text{CuSCN}$, and $\text{MoS}_2$.
- **Parametric Sensitivity Analysis:** Impact of absorber thickness, defect density ($N_t$), and doping concentration on photovoltaic metrics ($V_{oc}$, $J_{sc}$, $FF$, and $\text{PCE}$).
- **Optoelectronic Characterization:** Current density–voltage ($J\text{--}V$) characteristics, External Quantum Efficiency ($\text{EQE}$), and recombination kinetics.

## Optimized Device Performance Summary
| Device Architecture | $V_{oc}$ (V) | $J_{sc}$ ($\text{mA/cm}^2$) | $FF$ (%) | $\text{PCE}$ (%) |
| :--- | :---: | :---: | :---: | :---: |
| $\text{FTO} / \text{In}_2\text{S}_3 / \text{LaScSe}_3 / \text{CuSCN}$ | 1.265 | 29.048 | 84.05 | 30.89 |

## Repository Structure
- `docs/` – Detailed material/layer specifications (`LaScSe3 - Detailed Specification.pdf`) and complete graphical analysis reports (`LaScSe3 - Visualization.pdf`).
- `simulation-data/` – Extracted SCAPS-1D numerical datasets across HTL configurations.

---

## Intellectual Property & Patent Notice
**© 2026 Vinay Mummidisetti. All Rights Reserved.**

The solar cell device architecture, material combinations, and optimization methodology documented in this repository are protected under a **Patent Pending** claim (*Application Awaiting Request for Examination*). 

No license—express, implied, or by estoppel—is granted under any patent rights or copyrights to copy, reproduce, modify, distribute, or commercially exploit the contents of this repository without prior written authorization from the author.
