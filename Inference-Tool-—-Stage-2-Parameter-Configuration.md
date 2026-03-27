# Inference Tool — Stage 2 Parameter Configuration

Set prior distributions and explore nuisance parameters before inference.

> ← Back to [[Inference Tool]]

---

## Overview

Stage 2 builds the prior distribution for every model parameter.  Parameters are split into two groups:

- **Grid parameters** — the physical axes of the emulator (e.g. `disk.mdot`, `KWD.d`, `Inclination`).  Bounds are seeded from the emulator's training-grid limits.
- **Inference / nuisance parameters** — additional degrees of freedom optimised alongside the grid parameters during MLE and MCMC.

---

## Grid Parameters

Each grid parameter gets:

| Control | Description |
|---------|-------------|
| **Fix** checkbox | Lock the parameter at a single value (δ-prior). Useful when a parameter is known from independent observations. |
| **Min / Max** | Lower and upper bounds of a **Uniform** prior: $\mathcal{U}(\text{Min}, \text{Max})$ |

Default bounds are populated from `emu.min_params` / `emu.max_params` — the extremes of the training grid.

### Parameter Mapping

| Index | Name | Emulator space | Physical meaning |
|-------|------|----------------|-----------------|
| 1 | `disk.mdot` | $\log_{10}(M_\odot\,\text{yr}^{-1})$ | Accretion disc mass-loss rate |
| 2 | `wind.mdot` | ratio (wind / disk) | Wind mass-loss rate |
| 3 | `KWD.d` | $r_\star$ | Wind launch radius |
| 4 | `KWD.mdot_r_exponent` | dimensionless | Radial mass-loss power law |
| 5 | `KWD.acceleration_length` | $\log_{10}(\text{cm})$ | Acceleration scale length |
| 6 | `KWD.acceleration_exponent` | dimensionless | Acceleration power law |
| 7 | `Boundary_layer.luminosity` | — | BL luminosity (only in `bl` grids) |
| 8 | `Boundary_layer.temp` | — | BL temperature (only in `bl` grids) |
| 9–11 | `Inclination` | degrees | Observer viewing angle (sparse / mid / full resolution) |

---

## Nuisance Parameters

These are not part of the emulator grid but are optimised alongside the physical parameters.

| Parameter | Symbol | Prior | Default range | Description |
|-----------|--------|-------|---------------|-------------|
| **Av** | $A_V$ | Uniform | 0 – 2 | Interstellar dust extinction in magnitudes.  Applied via the CCM89 extinction law: $f \cdot 10^{-0.4\, A_V\, A_\lambda(R_V)}$ |
| **log_scale** | $\ln\Omega$ | Uniform | −30 – −20 | Natural log of the flux scaling factor.  Absorbs the distance and solid-angle geometry between the emulated spectrum and the observation. |
| **log_amp** | $\ln a$ | **Normal** | centre −55, ±2σ = [−60, −50] | Natural log of the GP global covariance amplitude.  Controls the flexibility of the Gaussian Process correction applied to the residuals.  Uses a Normal prior $\mathcal{N}(\mu, \sigma)$ where the UI shows centre ± 2σ. |
| **log_ls** | $\ln l$ | Uniform | 1 – 8 | Natural log of the GP global covariance length scale.  Controls the smoothness of the GP correction. |

> **Tip:** `log_amp` and `log_ls` affect the GP correction on the *residuals*, not the mean emulated spectrum directly.  If the emulator already matches the observation well, these parameters have little effect.  If the fit is poor, a large `log_amp` lets the GP absorb more model mismatch — but too much flexibility risks overfitting noise.

---

## Nuisance Parameter Playground

The **Nuisance Parameter Playground** is a collapsible accordion that appears before the prior configuration table.  It provides an interactive way to build intuition for the nuisance parameters before committing to prior bounds.

### Motivation

Physical grid parameters can often be estimated from prior knowledge of the system (e.g. published mass-accretion rates, known inclination).  Nuisance parameters, however, have no intuitive astrophysical interpretation — an astronomer has no reason to know that `log_scale ≈ −25` is a reasonable starting point.  If priors are set too wide, the Nelder-Mead optimiser in Stage 3 will struggle to find the minimum in the resulting high-dimensional space.

The playground lets users:

1. **See** how each nuisance parameter shifts the emulated spectrum relative to the observation.
2. **Find** a rough range where the emulated spectrum is "close enough" to the data.
3. **Carry** those values into the prior bounds for MLE/MCMC.

### How It Works

The playground generates an emulated spectrum with **physical parameters held at the midpoint** of each training range, then applies the nuisance transformations controlled by four sliders:

| Slider | Range | Effect on spectrum |
|--------|-------|--------------------|
| **Av** | 0 – 5 | Reddens and dims the spectrum (extinction law) |
| **log_scale** | −35 – −10 | Shifts the overall flux level up or down |
| **log_amp** | −70 – −40 | Widens the ±1σ GP uncertainty envelope (shaded band) |
| **log_ls** | 0 – 15 | Changes the smoothness of the GP correction |

The spectrum reconstruction follows the same pipeline used during inference:

1. Run the emulator at the midpoint parameters → PCA weights
2. Reconstruct flux: $\hat{f} = \mathbf{w} \cdot (\mathbf{E} \odot \boldsymbol{\sigma}_f) + \boldsymbol{\mu}_f$
3. Apply extinction: $\hat{f} \cdot 10^{-0.4\, A_V\, A_\lambda}$
4. Apply flux scaling: $\hat{f} \cdot e^{\ln\Omega}$
5. Compute GP uncertainty envelope: $\hat{f} \pm \sqrt{e^{\ln a}}$

The resulting Altair chart overlays:
- **Cyan line** — the observation (within the current wavelength window and flux transform)
- **Orange line** — the emulated spectrum at midpoint physical parameters
- **Orange shaded band** — ±1σ GP uncertainty envelope from `log_amp`

### Recommended Workflow

1. Open the playground accordion.
2. Adjust **log_scale** first until the orange line roughly matches the overall flux level of the cyan observation.
3. Adjust **Av** to correct any reddening mismatch (the blue/UV end should rise or fall).
4. Note the slider values — these become sensible centres for your prior bounds.
5. Set the prior Min/Max in Stage 2's table to a window around those values to the point where you starting thinking they aren't matching well.
6. `log_amp` and `log_ls` can edit the uncertainity confidence intervals. Make sure they aren't massively too large or small, but reasonable. 

---

## Prior Types

| Distribution | Parameters | Used for |
|-------------|------------|----------|
| **Uniform** $\mathcal{U}(a, b)$ | Min, Max | All parameters except `log_amp` |
| **Normal** $\mathcal{N}(\mu, \sigma)$ | Centre, ±2σ bounds | `log_amp` only |
| **Delta** $\delta(x_0)$ | Fixed value | Any parameter with the Fix checkbox ticked (very tight prior) |
