# Inference Tool — Stage 1 Setup & Data Loading

Select a grid dataset, trained emulator, and the spectrum to fit.

> ← Back to [[Inference Tool]]

---

## Overview

Stage 1 configures the three inputs needed for inference:

1. **Grid dataset** — the Sirocco parameter grid the emulator was trained on.
2. **Trained emulator** — a `.npz` file containing the PCA + GP spectral emulator.
3. **Spectrum** — either an uploaded observation or a test-grid simulation for validation.

---

## Grid & Emulator Selection

### Grid Selector

The dropdown scans `Grid-Emulator_Files/` for `.npz` emulator files and extracts unique grid stem names (everything before `_emu_`).  The stem encodes the Sirocco grid version and physics variant, e.g. `speculate_cv_bl_grid_v87f`.

### Emulator Selector

Filters the `.npz` files to those matching the selected grid, then presents a second dropdown.  The emulator filename also encodes which parameter indices it covers — these are parsed and shown in the **Parameter Key** accordion.

### Parameter Detection

Parameter indices are parsed from the digits after `_emu_` in the filename.  For CV grids, known conventions are applied automatically:

- Inclination variants (indices 9, 10, 11) are always included.
- Boundary-layer parameters (indices 7, 8) are included unless the grid name contains `_no_bl_` or `_no-bl_`.

---

## Data Sources

### Observation File

Upload a CSV with columns `Wavelength` and `Flux`.  An optional `error` column provides per-pixel uncertainties; if absent, Speculate fits a smooth continuum and assigns a fixed continuum-relative fallback uncertainty at each pixel.

For user-uploaded spectra, the current generic fallback is a conservative 5 % of the fitted continuum.

If an imported file carries `sigma_source = synthetic_sirocco_continuum` and still has no `error` column, the inference notebook instead uses the same fixed 2 % Sirocco synthetic fallback as the validation test-grid path.

- Drag-and-drop into the upload area, or select from previously uploaded files in `observation_files/`.
- Files can be deleted via the 🗑️ button.

### Test Grid (Validation)

For Sirocco test-grid spectra, Speculate does **not** estimate epsilon at runtime.  It uses a fixed 2 % continuum-relative fallback, chosen once from the offline calibration study in `regression_tests/calibrate_sirocco_sigma.py`.

That one-off study scanned candidate windows across the full CV spectrum range, measured robust fractional continuum residuals in the cleanest windows for representative `run0.spec` inclinations (30°, 55°, 80°), and then rounded the conservative result to 2 %.

Select a spectrum from the paired Sirocco validation test grid.  This mode:

- Reads raw `.spec` files from `sirocco_grids/<testgrid_name>/`.
- Lets you pick a viewing inclination (30°–85° in 5° steps).
- Loads the `grid_run_lookup_table.parquet` to display **ground truth** parameters alongside inference results, enabling direct validation.

Ground truth parameters are automatically converted to emulator space:
- `disk.mdot` → log₁₀
- `wind.mdot` → ratio (wind / disk)
- `KWD.acceleration_length` → log₁₀

---

## Wavelength Range & Flux Transform

### Wavelength Slider

A range slider restricts the fitting window within the emulator's valid range (inset by 10 Å from each edge to avoid boundary effects).  Only data within this window is used for MLE/MCMC.

### Flux Transform

The dropdown selects how fluxes are transformed before fitting:

| Transform | Description |
|-----------|-------------|
| **linear** | No transform (raw flux values) |
| **log** | $\log_{10}(f)$ — compresses dynamic range |
| **scaled** | $f / \bar{f}$ — divides by the mean flux |

The transform is auto-detected from the emulator filename (`_log_`, `_scaled_`), but can be overridden.  The same transform is applied to both the observation and the emulator output so they are compared on the same scale.

---

## Spectrum Preview

The **View Selected Spectrum** accordion shows an interactive Altair chart of the loaded data within the current wavelength window and flux transform.  If the loaded spectrum includes an `error` column, the preview also shows a cyan uncertainty band after propagating those errors through the selected flux transform.  This is a quick sanity check before proceeding to Stage 2.
