# Inference Tool — Stage 2 Parameter Configuration

Decide which parameters are free, which are fixed, and what prior each free parameter follows.

> ← Back to [[Inference Tool]]

---

## Overview

Stage 2 builds the prior dictionary that Stages 3 and 4 use. Grid
parameters inherit default bounds from the loaded emulator's training
range (`emu.min_params`, `emu.max_params`); nuisance parameters use
observation-aware defaults that are recomputed each time the wavelength
window or flux scale changes. Any parameter can be frozen at
a chosen value, in which case it is held constant through both MLE and
MCMC. The page also includes a **Parameter Playground** for visually
sanity-checking the model before committing to prior bounds.

Five nuisance parameters are exposed: extinction `Av`, an overall
distance/solid-angle scale shown as **Distance (pc)**, a first-order Chebyshev continuum tilt
`cheb_1`, and the global GP covariance hyperparameters `log_amp` and
`log_ls`. Distance uses a Normal prior. For recognised bundled observations,
the selected filename also loads the source-specific mixed inclination prior:
quoted `±` measurements are Normal and cited lower–upper ranges are Uniform.
`log_amp` is calibrated from the
observational uncertainty instead of midpoint model residuals, so it starts
from a noise-informed scale without being taught to forgive a poor initial
spectrum.

The default **Fix** checkboxes depend on the Stage 1 data source, reflecting the
migration to including nuisance parameters in inference:

- **Test Grid (Validation)** data: `Av` and **Distance** default to **fixed**
  (synthetic spectra carry no extinction and share the 100 pc reference
  distance), while `cheb_1`, `log_amp`, and `log_ls` default to **free** — for
  both MLE and MCMC.
- **Observation File** data: every nuisance parameter defaults to **free**.

(`continuum-normalised` fits still pin Distance regardless of data source; see
below.) Grid parameters always default to free, and any default can be changed
before running MLE.

For observational spectra, Stage 2 also includes an optional **Enable fixed
local covariance kernels (adds 1 MLE pre-fit)** checkbox. It is off by
default. When enabled, Stage 3 uses residual peak utilities after an initial
MLE pre-fit to place fixed local covariance kernels around strong residual
features, then reruns the MLE with those kernels included in the covariance
matrix. This control is hidden for **Test Grid (Validation)** data, where
truth-recovery residuals should remain visible.

## Parameter Groups

### Grid Parameters

Grid parameters are the emulator axes themselves. Their default lower and upper bounds come from `emu.min_params` and `emu.max_params`.

| Control | What it does |
|---------|---------------|
| **Fix** | Freezes the parameter at the current value |
| **Value** | Sets the start or fixed value for Uniform rows |
| **Min / Max** | Sets hard support for Uniform rows |
| **Center / −2σ / +2σ** | Sets the mean and displayed four-sigma span for Normal rows |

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

Most grid parameters remain Uniform over emulator-space bounds. A trainable
**Inclination** axis is the exception for a recognised bundled observation:

| Observation | Inclination prior |
|-------------|-------------------|
| IX Vel | Normal, 57 ± 2° |
| RW Sex | Uniform, 28–40° |
| RW Tri | Normal, 72.5 ± 2.5° |
| UX UMa | Normal, 71.0 ± 0.6° |
| V3885 Sgr | Uniform, 45–70° |
| FeLoBAL composite | Uniform, 70–85°; start 77° |
| LoBAL composite | Uniform, 70–85°; start 77° |
| non-BAL composite | Uniform, 10–25°; start 17° |
| HiBAL composite | Uniform, 10–85°; start 55° |
| HiLoBAL composite | Uniform, 10–85°; start 55° |

Normal inclinations retain their Gaussian density. Uniform ranges are
intersected with emulator support; RW Sex therefore uses 30–40° with the
bundled grid. An emulator with a fixed inclination has no row to override.

### Nuisance Parameters

These are not part of the emulator grid, but they are optimised alongside the grid parameters.

| Parameter | Prior type | Current default bounds |
|-----------|------------|------------------------|
| **Av** | Uniform | 0.0 to 2.0 |
| **Distance (pc)** | Normal | bundled observations use their Table A1 mean and 1σ; other files default to centre 100 pc with UI bounds 90–110 pc (±2σ) |
| **cheb_1** | Uniform | -0.5 to 0.5 |
| **log_amp** | Normal | centred on the observational variance, with UI bounds shown as centre ± 5 by default |
| **log_ls** | Uniform | 1.0 to 8.0 |

Notes:

- The backend still stores the `log_scale` parameter as the natural-log flux multiplier. The UI converts the entered distance using `log_scale = 2 ln(100 pc / distance)`. The Normal distance prior is defined in parsecs, restricted to positive distances, and transformed exactly (including the probability-density Jacobian). Center and sigma describe the Normal before excluding nonpositive distances; the prior is generally not Normal in `log_scale`.
- The Distance row must be checked deliberately before MLE when it is free. Its centre is the target distance and its -2σ/+2σ fields define the distance uncertainty.
- The bundled files use the same distance and inclination values documented in [[Benchmark Suite — Tier 3 Observational Spectra]]. The continuum-normalised AGN composites use 100 ± 0.01 pc, with Distance fixed at the neutral 100 pc reference in continuum-normalised mode.
- For `continuum-normalised` fits, Distance is fixed at 100 pc by default because continuum normalisation removes the absolute flux scale needed for a physical distance estimate.
- `log_amp` is auto-centred from the current observational uncertainty, not from model-data residuals, so it does not learn to forgive a poor midpoint model. Stage 3 applies the same conservative optimiser guard used by Tier 2 benchmarks: free `global_cov:log_amp` is hard-bounded to centre −3.2σ / +1.6σ, where σ is the prior width set by the ±2σ fields (−8/+4 at the default σ = 2.5). Widening or narrowing the prior range moves the hard bounds with it.
- `cheb_1` applies a first-order Chebyshev tilt to the continuum.
- **Enable fixed local covariance kernels (adds 1 MLE pre-fit)** does not add user-editable parameters. It is available for observational spectra only. It asks Stage 3 to run a global-covariance MLE pre-fit, detect residual peaks, construct fixed `local_cov` kernels, and refit the normal model parameters under the expanded covariance when kernels are accepted.

## Parameter Playground

The playground is a pre-fit visual aid, not a separate inference engine.

It lets you:

- compare the current observation against a midpoint emulator spectrum
- adjust physical and nuisance parameters before committing to prior ranges
- inspect how extinction, scaling, continuum tilt, and GP settings change the preview

The preview uses the same wavelength window and flux-scale conventions as the rest of the inference notebook.

When Stage 1 is using **Test Grid (Validation)** data, the ground-truth callout includes an **Export ground truth to parameter playground** button.  This seeds the physical parameter sliders from the lookup-table truth and sets the synthetic nuisance defaults to `Av = 0`, `Distance = 100 pc`, and `cheb_1 = 0`; GP controls keep their usual uncertainty-driven defaults.

## Prior Types

| Distribution | Used for |
|-------------|----------|
| **Uniform** | Generic grid parameters, `Av`, `cheb_1`, `log_ls`, and published inclination ranges |
| **Normal** | `Distance`, `log_amp`, and published `±` inclination measurements |
| **Fixed value** | Any parameter whose **Fix** checkbox is enabled |

## Behind The Scenes

- Stage 2 keeps grid-parameter bounds in emulator space so later stages pass values directly into the model.
- Distance is a UI wrapper over backend `log_scale`. With `SpectrumModel(norm=True)`, 100 pc maps to `log_scale = 0`, so the emulator's stored normalisation is the reference flux scale.
- The emulator's stored per-spectrum normalisation factor is interpolated across parameter space when restoring the absolute flux level. For linear and continuum-normalised emulators this interpolation happens in $\log_{10}$ space (geometric interpolation), because mean fluxes span orders of magnitude along the log-spaced grid axes and linear interpolation would systematically overestimate the continuum between grid nodes. Log-scale emulators store additive mean-log-flux offsets, which are interpolated directly.
- In continuum-normalised mode, that reference is retained only as a neutral fixed scale; the fit should be interpreted as shape-based rather than as a distance measurement.
- `log_amp` and `log_ls` control the global covariance correction used during inference rather than the emulator mean prediction itself.
- Local covariance kernels, when enabled, are likelihood nuisance terms. They are inserted after an initial MLE residual check and are not part of the physical grid or Sirocco export payload.

## Troubleshooting

- **The parameter table is empty**: load an emulator first in Stage 1.
- **The default nuisance bounds look unusual**: they are observation-dependent and are re-estimated for the current wavelength window and flux scale.
- **You want a simpler fit first**: fix nuisance parameters you do not want MLE or MCMC to move.
