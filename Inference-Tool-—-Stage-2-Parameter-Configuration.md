# Inference Tool — Stage 2 Parameter Configuration

Decide which parameters are free, which are fixed, and what prior each free parameter follows.

> ← Back to [[Inference Tool]]

---

## Overview

Stage 2 builds the prior dictionary that Stages 3 and 4 use. Grid
parameters inherit default bounds from the loaded emulator's training
range (`emu.min_params`, `emu.max_params`); nuisance parameters use
observation-derived defaults that are recomputed each time the
wavelength window or flux scale changes. Any parameter can be frozen at
a chosen value, in which case it is held constant through both MLE and
MCMC. The page also includes a **Parameter Playground** for visually
sanity-checking the model before committing to prior bounds.

Five nuisance parameters are exposed: extinction `Av`, an overall
log-flux scaling `log_scale`, a first-order Chebyshev continuum tilt
`cheb_1`, and the global GP covariance hyperparameters `log_amp` and
`log_ls`. `log_amp` uses a Normal prior; the others use Uniform priors.

## Parameter Groups

### Grid Parameters

Grid parameters are the emulator axes themselves. Their default lower and upper bounds come from `emu.min_params` and `emu.max_params`.

| Control | What it does |
|---------|---------------|
| **Fix** | Freezes the parameter at the current value |
| **Value** | Sets the centre or fixed value |
| **Min / Max** | Sets the Uniform-prior bounds for free parameters |

The current name mapping includes:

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
| 9 to 11 | Inclination variants, depending on the emulator that was loaded |

Parameters that are stored in emulator log-space are labelled accordingly in the UI.

### Nuisance Parameters

These are not part of the emulator grid, but they are optimised alongside the grid parameters.

| Parameter | Prior type | Current default bounds |
|-----------|------------|------------------------|
| **Av** | Uniform | 0.0 to 2.0 |
| **log_scale** | Uniform | auto-centred, then ±5 around that centre |
| **cheb_1** | Uniform | -0.5 to 0.5 |
| **log_amp** | Normal | auto-centred, with UI bounds shown as centre ± 5 |
| **log_ls** | Uniform | 1.0 to 8.0 |

Notes:

- `log_scale` is auto-centred from the observation-to-emulator flux ratio inside the current wavelength window.
- `log_amp` is auto-centred from the current residual variance estimate.
- `cheb_1` applies a first-order Chebyshev tilt to the continuum.

## Parameter Playground

The playground is a pre-fit visual aid, not a separate inference engine.

It lets you:

- compare the current observation against a midpoint emulator spectrum
- adjust physical and nuisance parameters before committing to prior ranges
- inspect how extinction, scaling, continuum tilt, and GP settings change the preview

The preview uses the same wavelength window and flux-scale conventions as the rest of the inference notebook.

## Prior Types

| Distribution | Used for |
|-------------|----------|
| **Uniform** | Grid parameters, `Av`, `log_scale`, `cheb_1`, and `log_ls` |
| **Normal** | `log_amp` |
| **Fixed value** | Any parameter whose **Fix** checkbox is enabled |

## Behind The Scenes

- Stage 2 keeps grid-parameter bounds in emulator space so later stages pass values directly into the model.
- `log_scale` is stored as a natural-log flux factor. In log-flux workflows it is still derived from a physical scaling factor, then applied consistently in the notebook preview and later fit stages.
- `log_amp` and `log_ls` control the global covariance correction used during inference rather than the emulator mean prediction itself.

## Troubleshooting

- **The parameter table is empty**: load an emulator first in Stage 1.
- **The default nuisance bounds look unusual**: they are observation-dependent and are re-estimated for the current wavelength window and flux scale.
- **You want a simpler fit first**: fix nuisance parameters you do not want MLE or MCMC to move.
