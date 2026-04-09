# Quick Fit — Stage 1 Grid Selection & Configuration

Select a raw Sirocco grid, choose parameters, and configure the spectral processing pipeline.

> ← Back to [[Quick Fit]]

---

## Overview

Stage 1 configures the inputs for model training.  Unlike the [[Inference Tool]], which loads a *pre-trained* GP emulator, Quick Fit starts from the **raw parameter grid** and builds its own emulator from scratch.  This stage selects which grid, parameters, wavelength range, flux transform, and PCA dimensionality to use.

---

## Grid Selector

The dropdown scans `Grid-Emulator_Files/` for `.npz` files containing `_grid_` in the filename — these are the raw Sirocco spectral grids (as opposed to `_emu_` files which are pre-trained GP emulators).

Each entry shows:
- The filename
- Number of grid points (spectra)
- Number of parameters

### Grid file contents

A `_grid_` `.npz` file contains:

| Key | Type | Description |
|-----|------|-------------|
| `grid_points` | `(N, P)` float array | Parameter values for each of the $N$ grid spectra across $P$ parameters |
| `flux_data` | dict | Mapping of grid keys → `{"flux": array, "header": dict}` |
| `wl` | `(W,)` float array | Wavelength grid in Ångströms |
| `param_names` | list of str | Parameter identifiers (e.g. `"param1"`, `"param3"`) |
| `grid_name` | str | Human-readable grid label |

Once a grid is selected, an info bar displays the grid shape and wavelength coverage.

---

## Parameter Multiselect

After a grid is loaded, the **parameter multiselect** lists every parameter axis in the grid.  Each option is labelled with its index and physical name from the parameter map:

| Index | Parameter | Description |
|-------|-----------|-------------|
| 1 | `disk.mdot` | Accretion disc mass-loss rate |
| 2 | `wind.mdot` | Wind mass-loss rate (ratio) |
| 3 | `KWD.d` | Wind launch radius |
| 4 | `KWD.mdot_r_exponent` | Radial mass-loss power law |
| 5 | `KWD.acceleration_length` | Acceleration scale length |
| 6 | `KWD.acceleration_exponent` | Acceleration power law |
| 7 | `Boundary_layer.luminosity` | BL luminosity (only in `bl` grids) |
| 8 | `Boundary_layer.temp` | BL temperature (only in `bl` grids) |
| 9–11 | `Inclination` | Observer viewing angle (sparse / mid / full) |

By default all parameters with index ≤ 9 are selected.  Deselecting a parameter removes it from the training input, effectively marginalising over that axis.

> **Tip:** Removing parameters you don't need (e.g. boundary-layer parameters for a `no-bl` grid) reduces the input dimensionality and can improve emulator accuracy.

---

## Wavelength Range

Two number inputs set the minimum and maximum wavelength in Ångströms.  Defaults are auto-populated from the grid's `wl` array.  Only flux within this window is used for PCA decomposition and subsequent training.

---

## Flux Scale

The flux transform dropdown determines how spectra are processed before PCA:

| Transform | Operation | When to use |
|-----------|-----------|-------------|
| **linear** | No transform | Default; preserves absolute flux values |
| **log** | $f \to \log_{10}(f)$ | Compresses dynamic range for spectra spanning orders of magnitude |
| **continuum-normalised** | $f \to f / f_{\text{cont}}$ | Removes the continuum shape; highlights spectral features |

The continuum $f_{\text{cont}}$ is estimated by a power-law fit to each spectrum individually.

> **Note:** Previous versions included "scaled" (divide by mean flux) and "continuum-subtracted" options.  These have been removed — the `log_scale` nuisance parameter already absorbs a multiplicative constant (making "scaled" redundant), and continuum subtraction is mathematically incompatible with the extinction correction (which is multiplicative on total flux, not residuals).

### Smoothing

An optional **Smooth Spectra** checkbox applies a 5-pixel boxcar kernel to every spectrum before PCA.  This suppresses high-frequency noise in the grid data at the cost of slightly reduced spectral resolution.

---

## PCA Components

The **PCA Components** slider (2–30, default 10) sets the number of principal components retained during dimensionality reduction.  More components capture finer spectral detail but increase the output dimensionality the NN/RBF must learn.

The PCA decomposition:

1. Computes the per-pixel mean $\mu_f$ and standard deviation $\sigma_f$ across all grid spectra.
2. Normalises: $\hat{f} = (f - \mu_f) / \sigma_f$
3. Fits `sklearn.decomposition.PCA` with $K$ components.
4. Stores: eigenspectra $\mathbf{E} \in \mathbb{R}^{K \times W}$, weights $\mathbf{w} \in \mathbb{R}^{N \times K}$, mean, and std.

The total variance explained is reported after training (Stage 2).

> **Tip:** 10 components is a good starting point for most Sirocco grids — it typically captures > 99 % of the variance.

---

## Model Type

| Option | Description |
|--------|-------------|
| **Neural Network** | An Optuna-tuned feed-forward NN trained on PCA weights, with multiple ensemble members for uncertainty estimation |
| **Grid Interpolation (Linear)** | `scipy.interpolate.RegularGridInterpolator` with linear interpolation on the structured parameter grid — no hyperparameter tuning, very fast, but no ensemble uncertainty |
