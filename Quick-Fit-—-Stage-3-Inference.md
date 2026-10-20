# Quick Fit — Stage 3 Inference

Load a trained Quick Fit model, configure parameters, and run chi-squared MLE.

> ← Back to [[Quick Fit]]

---

## Overview

Stage 3 performs a point fit using a trained Quick Fit model (exported in Stage
2) and either an observational spectrum or a paired test-grid spectrum. It
mirrors parts of the [[Inference Tool]]'s optimisation stage but uses a simpler
spectral chi-squared cost function — there is no GP residual correction or
Bayesian prior-density term. The displayed parameter bounds are hard limits on
the Quick Fit optimiser's search space; they do not add a prior probability or
Gaussian penalty. Physical emulator parameters must remain within the
emulator's trained range.

---

## Pre-trained Model Selector

The dropdown scans `Grid-Emulator_Files/` for exported Quick Fit NPZ files:

- `_qfnn_` for a single neural network
- `_qfnn-ensemble_` for an ensemble neural network
- `_qfgi_` for grid interpolation

Each entry is tagged with its model type.

When a model is loaded, it reconstructs the full emulator pipeline from the self-contained `.npz`:

- **NN models:** PyTorch `QuickFitNN` instances are rebuilt from the saved state dicts and architecture configs.
- **Grid interpolation models:** `scipy.interpolate.RegularGridInterpolator` instances are reconstructed from the stored grid points and PCA weights.
- **PCA data:** Eigenspectra, mean, std, and wavelength array are loaded for spectrum reconstruction.
- **Distance metadata:** Stores per-spectrum normalisation factors so 100 pc can be used as the reference flux scale during inference.
- **Scalers:** Input and output normalisation parameters are restored.

An info callout displays the model type, number of ensemble members, parameter count, flux scale, and wavelength range.

> **Note:** You do not need to have trained the model in the current session — any previously exported Quick Fit `.npz` file can be loaded directly.

---

## Data Source

The **Data Source** dropdown selects between two spectrum sources:

| Source | What Quick Fit loads |
|--------|----------------------|
| **Observation File** | A local or uploaded table from `observation_files/` |
| **Test Grid** | A synthetic Sirocco spectrum from the paired `*_testgrid_*` dataset for the loaded Quick Fit model |

---

## Observation File Input

### File Selector

A dropdown lists CSV and TXT observation files from `observation_files/`. The table provides wavelength and flux, plus optional per-pixel `error` values. If errors are absent, Quick Fit estimates a fallback uncertainty from the observation continuum.

Bundled filenames beginning with `CV:` are available only when a CV model is
selected, while `AGN:` demonstrations are available only for AGN models.
Untagged user uploads remain available for every model family.

If an imported file carries `sigma_source = synthetic_sirocco_continuum` and still has no `error` column, Quick Fit instead uses the same fixed 2 % Sirocco synthetic fallback as the Inference tool.  No runtime epsilon calibration is performed.

### Drag-and-Drop Upload

Open the **Observation file format** info accordion beneath the upload area for a short guide to the accepted format. It starts collapsed.

The **Format guide** tab lists the format rules. The **CSV**, **TXT (spaces)**, **TXT (tabs)**, and **No headers** tabs each show a small synthetic example and a **Download example** button for that file.

CSV and TXT files must be UTF-8 text, with columns separated by commas, tabs, or spaces. Use case-insensitive `WAVELENGTH` and `FLUX` headers, with optional `ERROR`. Without headers, provide exactly two or three numeric columns in that order. Blank lines and lines beginning with `#` are allowed. The loader sorts rows by wavelength and does not convert units.

Uploads are validated before saving to `observation_files/`; an invalid upload does not replace an existing file. After a successful upload, the file list refreshes. Select any uploaded file in the dropdown and click **Delete Selected** to remove it; the list then refreshes again. This also works for malformed files already on disk. The button is disabled for an empty selection and for all bundled CV and AGN demos, which also cannot be overwritten by an upload.

The upload widget’s **Click to clear file** link also deletes the file successfully saved by that upload box and refreshes the observation list. It targets that upload even when a different observation is selected in the dropdown. Clearing a rejected upload leaves existing files and bundled demos untouched.

File deletion is available even when no model is loaded or the selected file cannot be read.

Quick Fit, Inference, Grid Inspector, and the Tier 3 benchmark picker use the same `observation_files/` directory within an installation. If another notebook is already open, reload it to see files added or removed elsewhere.

---

## Test Grid Input

When **Test Grid** is selected, Quick Fit uses the loaded model's `grid_name` metadata to find the paired `*_testgrid_*` dataset from the shared grid registry.  For example, a model trained on `speculate_cv_no-bl_grid_v87f` maps to `speculate_cv_no-bl_testgrid_v87f`.

Quick Fit then builds the selectable run list from `grid_run_lookup_table.parquet`:

- If `sirocco_grids/<test_grid_name>/` already contains the lookup table and spectra, those local files are used.
- If the lookup table is missing, Quick Fit downloads it from the corresponding HuggingFace dataset repository under `sirocco-rt/<test_grid_name>`.
- When a selected run file is not present locally, Quick Fit downloads only that spectrum from the same HuggingFace dataset, preferring `runN.spec.xz` and falling back to `runN.spec`.

The run selector chooses the test-grid spectrum, and the inclination selector chooses the `.spec` flux column using the grid registry's inclination mapping.  The loaded test-grid spectrum is converted into the same internal dataframe shape as an observation, with wavelength, flux, synthetic Sirocco uncertainty, continuum, and `sigma_source = synthetic_sirocco_continuum`.

The loaded-spectrum callout reports the selected run, inclination, point count, and the lookup-table ground truth values in emulator space.  Because these spectra are generated directly by Sirocco, Quick Fit fixes **Av = 0** and **Distance = 100 pc** by default in the parameter configuration when a test-grid spectrum is active.

The same callout includes an **Export ground truth to parameter playground** button.  Clicking it seeds the playground's physical sliders from the lookup-table truth and sets the synthetic nuisance defaults to **Av = 0**, **Distance = 100 pc**, and **cheb_1 = 0**.

### Wavelength Range

A range slider restricts the fitting window within the model's valid wavelength range.  Only data within this window is used for the chi-squared calculation.

The **View Selected Spectrum** preview uses the same observation transform as the fit itself.  If the loaded spectrum includes an `error` column, the preview also shows a cyan uncertainty band after propagating those errors through the selected flux transform.

---

## Flux Transform

The **Observation Flux Transform** dropdown starts at `"linear"` (no
transform). For a non-linear model it also offers the emulator's training
scale, detected from model metadata or filename. Changing models never applies
that transform automatically because the selected observation may already be
pre-processed.

| Scale | Transform applied to observation |
|-------|----------------------------------|
| **linear** | No change |
| **log** | $f_{\text{obs}} \to \log_{10}(f_{\text{obs}})$, errors propagated as $\sigma \to \sigma / (|f| \ln 10)$ |
| **continuum-normalised** | $f_{\text{obs}} \to f_{\text{obs}} / f_{\text{cont}}$ (power-law continuum estimate) |

---

## Parameter Configuration

The parameter configuration table lists all model parameters plus three **nuisance parameters**.

### Grid Parameters

For each physical parameter in the trained model:

| Control | Description |
|---------|-------------|
| **Fix** | Lock at a single value (excluded from optimisation) |
| **Value / Min / Max** | Uniform-prior start and hard optimizer support |
| **Center / −2σ / +2σ** | Normal-prior mean and displayed uncertainty span |

Generic parameter bounds come from the training grid's parameter extremes.
For a recognised bundled observation, a trainable Inclination row instead
loads its published Normal centre and ±2σ interval, or its published Uniform
range. Quick Fit uses the displayed endpoints as bounded optimiser limits.

### Nuisance Parameters

| Parameter | Symbol | Default | Range | Description |
|-----------|--------|---------|-------|-------------|
| **Av** | $A_V$ | 0.0 | 0 – 2 | Dust extinction in magnitudes.  Applied via `fitzpatrick99` if the `extinction` package is installed; otherwise skipped.  Fixed by default for Test Grid data; free for Observation data |
| **Distance (pc)** | $d$ | Observation-specific; otherwise 100 pc | Normal Center / −2σ / +2σ | Distance prior wrapper for the backend flux scale, using 100 pc as the reference distance. Fixed by default for Test Grid data and for continuum-normalised fits; free for Observation data |
| **cheb_1** | $c_1$ | 0.0 | −0.5 – 0.5 | First-order Chebyshev polynomial coefficient for a multiplicative continuum correction.  Free by default |

Unlike the full [[Inference Tool]], Quick Fit does **not** include GP covariance parameters (`log_amp`, `log_ls`).  The nuisance parameter set is intentionally minimal.

The default **Fix** checkboxes follow the migration to including nuisance parameters in inference: **Test Grid** spectra fix `Av` and **Distance** (synthetic spectra have no extinction and share the 100 pc reference distance) while leaving `cheb_1` free, whereas **Observation** data leaves every nuisance parameter free.

Quick Fit requires an explicit acknowledgement if **Distance (pc)** is left
free before the fit starts. This confirms that **Center** is the target distance
and the **−2σ / +2σ** fields describe its Normal uncertainty.

The bundled files use the same distance and inclination values
documented in [[Benchmark Suite — Tier 3 Observational Spectra]].

> **Tip:** `cheb_1` is free by default.  Fix it if the flux transform already captures the continuum and you do not want the fit to add a residual tilt.

> **Continuum-normalised fits:** Distance is fixed at 100 pc by default because the continuum transform removes the absolute flux scale needed for a physical distance estimate.  The resulting fit should be interpreted as shape-based.

---

## Chi-squared MLE

### Cost Function

The optimiser minimises:

$$\chi^2 = \sum_i \left( \frac{f_{\text{obs},i} - f_{\text{model},i}}{\sigma_i} \right)^2$$

For the bundled observations, the catalogue values only prefill the
parameter controls. A Normal row's displayed ±2σ interval is its finite search
interval; a Uniform row uses its published Min/Max range. Quick Fit does not add
a Gaussian penalty inside those bounds.

The model spectrum is generated as:

1. **Normalise** input parameters using the stored min-max scaler.
2. **Predict** PCA weights via the NN ensemble mean (or grid interpolation).
3. **Reconstruct** flux: $f = \mathbf{w} \cdot (\mathbf{E} \odot \sigma_f) + \mu_f$
4. **Restore normalisation** from the saved per-spectrum normalisation factors, when present. For linear and continuum-normalised emulators the factor at off-grid parameters is interpolated in $\log_{10}$ space (geometric interpolation), because the mean flux varies by orders of magnitude across the log-spaced grid axes; interpolating it linearly systematically overshoots the continuum between grid nodes. Log-scale emulators store additive mean-log-flux offsets, which are already geometric in flux and are interpolated directly.
5. **Convert to linear** — if the emulator was trained in log space, convert $f \to 10^{f}$ so that nuisance transforms are applied in linear flux space.
6. **Apply extinction** (Av) if non-zero.
7. **Apply Chebyshev correction** (cheb_1) if non-zero.
8. **Apply distance scaling** with `log_scale = 2 ln(100 pc / distance)`. For continuum-normalised fits, Distance is fixed at 100 pc by default, so this scale is neutral.
9. **Convert back** — if in log mode, convert back to $\log_{10}$ for comparison.
10. **Interpolate** the model onto the observation’s wavelength grid.
11. **Compute** spectral $\chi^2$ against the observation.

> **Note:** Steps 4 and 8 ensure that nuisance parameters (extinction, scaling, Chebyshev tilt) are always applied multiplicatively in linear flux space, even when the emulator outputs $\log_{10}(f)$.  This avoids the mathematically incorrect application of multiplicative corrections in logarithmic space.

### Optimiser Options

| Method | Type | Notes |
|--------|------|-------|
| **CMA-ES** | Evolutionary strategy | Current default; population-based and robust for complex, multi-modal landscapes.  Requires the `cma` package (`pip install cma`).  Initial guess is set to the midpoint of bounds with $\sigma_0 = 0.5$. |
| **Nelder-Mead** | Derivative-free simplex | Robust simplex search for moderate dimensions. Uses adaptive simplex. |
| **L-BFGS-B** | Quasi-Newton (bounded) | Faster convergence on smooth surfaces; uses box bounds from Min/Max |

**Max Iterations** defaults to 20000. **Restarts** defaults to 3; the first run uses the configured initial values, and later restarts begin from random points inside the active bounds.

### Uncertainty Estimation

**Ensemble errors** (NN only) — Each ensemble member is used as a *separate*
emulator and the same MLE fit is re-run independently. The
standard deviation of best-fit values across ensemble members quantifies model
uncertainty.

> **Note:** These are frequentist point estimates, not full posteriors.  For publication-quality uncertainties, use the [[Inference Tool]]'s MCMC (Stage 4).
