# Quick Fit — Stage 4 Results & Export

Inspect the best-fit spectrum, residuals, and parameter uncertainties; export results.

> ← Back to [[Quick Fit]]

---

## Overview

Stage 4 presents the output of the chi-squared MLE from Stage 3.  It provides visual diagnostics and tabular summaries, plus CSV, JSON, and Sirocco `.pf` export.

---

## Convergence Summary

A callout at the top reports:

| Metric | Description |
|--------|-------------|
| **χ²** | Raw chi-squared value at the best-fit point |
| **Reduced χ²** | $\chi^2_\nu = \chi^2 / (N_{\text{data}} - N_{\text{free}})$ — values near 1 indicate a good fit |
| **Iterations** | Number of function evaluations performed |
| **Time** | Wall-clock time for the optimisation |
| **Converged** | Whether the optimiser reported successful convergence |

---

## Best-Fit Spectrum Overlay

An interactive Altair chart overlays:

- **Cyan line** — the observation (within the fitted wavelength window and flux transform)
- **Orange line** — the best-fit emulated spectrum after nuisance-parameter corrections (extinction, Chebyshev, flux scaling)
- **Orange shaded band** — the ensemble spread (min/max across NN ensemble members) if multiple models are available

Both the observation and model are plotted on the same flux scale used during fitting (linear, log, or continuum-normalised).

> **Tip:** Zoom and pan the chart to inspect specific spectral features.  Large residuals near strong emission or absorption lines may indicate that more PCA components are needed.

---

## Normalised Residuals

Below the overlay, a scatter plot shows the normalised residuals:

$$r_i = \frac{f_{\text{obs},i} - f_{\text{model},i}}{\sigma_i}$$

A dashed grey line at $r = 0$ is shown for reference.  Ideally, residuals should be randomly scattered around zero with no systematic trends.  Common patterns to watch for:

| Pattern | Possible cause |
|---------|---------------|
| Systematic tilt | Try enabling `cheb_1` in the parameter configuration |
| Large residuals at specific lines | The PCA basis may not have enough components to capture narrow features |
| Overall offset | Check the `log_scale` parameter range |

---

## Parameter Summary Table

A table lists every parameter (physical + nuisance) with:

| Column | Description |
|--------|-------------|
| **Parameter** | Human-readable name |
| **Best Fit** | Value at the chi-squared minimum |
| **±1σ (Ensemble)** | Standard deviation of best-fit values across individual ensemble members (NN only) |
| **Status** | "Free" or "Fixed" |

Parameters marked "Fixed" show dashes for uncertainties since they were not optimised.

---

## Export

### CSV Export

Saves a `quickfit_<model>_params.csv` file to `exports/` with columns: `parameter`, `value`, `ensemble_1sigma`.

### JSON Export

Saves a `quickfit_<model>_summary.json` file to `exports/` with structured output:

```json
{
  "source_model": "speculate_cv_no-bl_grid_v87f_qfnn_12345610_linear.npz",
  "chi2": 142.35,
  "converged": true,
  "parameters": {
    "disk.mdot": {
      "value": -8.234,
      "fixed": false,
      "ensemble_1sigma": 0.008
    }
  }
}
```

### Sirocco Parameter File (.pf) Export

Saves a `quickfit_export_<timestamp>.pf` file to `exports/` formatted as a Sirocco parameter file.  The best-fit emulator parameters are converted back to physical units using the parameter map, and nuisance parameters (Av, log_scale, cheb_1) are recorded in the file header as comments.  This allows direct use of Quick Fit results as input to Sirocco simulations.
