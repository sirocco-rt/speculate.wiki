# Quick Fit — Stage 1 Grid Selection & Configuration

Decide whether Quick Fit will load a pretrained model or build a new lightweight surrogate from a local Sirocco grid.

> ← Back to [[Quick Fit]]

---

## Overview

Stage 1 is a router. It exposes two paths: load a pretrained Quick Fit
NPZ from `Grid-Emulator_Files/` and skip directly to inference, or pick
a local Sirocco grid and configure the preprocessing for a new training
run. The HuggingFace Space supports only the pretrained-model path; the
local training controls are hidden there.

If training locally, this stage also fixes every preprocessing decision
that propagates through the rest of the workflow: which grid axes are
emulator inputs, the wavelength window, the flux scaling, optional
Gaussian smoothing, the PCA dimension, the surrogate type (neural network
or linear grid interpolation), and ensemble / Optuna toggles for the
neural-network path.

## Workflow

1. **Select a pretrained model** if you want inference only, or choose a **local grid** to train a new Quick Fit model.
2. **Choose the active parameters** for the local training path.
3. **Set wavelength range, flux scale, smoothing, and PCA size**.
4. **Choose the model type**: neural network or linear grid interpolation.
5. **Optionally enable ensemble mode and Optuna search** for the neural-network path.

## Controls

| Control | What it does |
|---------|---------------|
| **Pre-trained model selector** | Loads an existing Quick Fit NPZ and skips local training setup |
| **Grid selector** | Chooses one of the known local Sirocco grid families in `sirocco_grids/` |
| **Parameter multiselect** | Chooses which grid axes are used as model inputs |
| **Min / Max Wavelength** | Restricts the spectral window used in PCA and training |
| **Flux Scale** | Chooses `linear`, `log`, or `continuum-normalised` preprocessing |
| **Smooth Spectra (Gaussian σ=2)** | Applies a Gaussian smoothing pass with `σ = 2` pixels before PCA |
| **PCA Components** | Sets the retained PCA dimension |
| **Test PCA Reconstruction** | Runs the current configuration through the PCA test path |
| **Model Type** | Switches between **Neural Network** and **Grid Interpolation (Linear)** |
| **Ensemble** | Trains multiple neural-network members for spread-based uncertainty |
| **Optuna Search** | Runs the current fixed Optuna search routine before neural-network training |

## Parameter Map

Quick Fit currently exposes these parameter indices:

| Index | Name |
|-------|------|
| 1 | `disk.mdot` |
| 2 | `wind.mdot` |
| 3 | `KWD.d` |
| 4 | `KWD.mdot_r_exponent` |
| 5 | `KWD.acceleration_length` |
| 6 | `KWD.acceleration_exponent` |
| 7 | `Boundary_layer.luminosity` |
| 8 | `Boundary_layer.temp` |
| 11 | `Inclination` |

Parameters 7 and 8 appear only for boundary-layer grids.

## Behind The Scenes

- Local training uses the Speculate grid-interface classes for the supported Sirocco grids.
- The grid dropdown defaults to `speculate_cv_no-bl_grid_v87f` when it is present under `sirocco_grids/`.
- HuggingFace mode is a real routing restriction, not just a UI hint: the notebook hides the local training path there.
- The PCA test path uses the same processed-grid configuration that Stage 2 later consumes for training.

## Troubleshooting

- **No raw grid appears**: Quick Fit expects a supported local dataset under `sirocco_grids/`.
- **Only pretrained models are available**: you are in hosted mode, or a local install is simulating hosted mode.
- **The parameter list looks shorter than expected**: boundary-layer parameters only appear for BL grids, and inclination is currently exposed through index 11.
