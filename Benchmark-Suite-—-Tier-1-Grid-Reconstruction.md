# Benchmark Suite — Tier 1 Grid Reconstruction

Measure how well the emulator reconstructs spectra on its own training grid using analytical leave-one-out diagnostics.

> ← Back to [[Benchmark Suite]]

---

## Overview

Tier 1 isolates emulator quality from inference: it asks how well the
emulator can reproduce its own training spectra under leave-one-out
cross-validation, with the PCA truncation floor and the GP interpolation
error reported separately so the dominant error source is visible. The
runner uses the closed-form leave-one-out identities of the trained GP
rather than re-fitting, which keeps it fast and well-defined for any
trained emulator. It produces both publication-facing scalar metrics
(PCA explained variance, aggregate Q², mean NLPD, LOO flux RMSE) and
the per-component / per-spectrum arrays that the live viewer uses for
interactive exploration.

Use Tier 1 as a fast first check after training and as a regression
baseline when iterating on PCA rank or kernel choice.

## Current Metrics

Tier 1 currently reports these scalar summaries when available:

| Metric | What it summarises |
|--------|---------------------|
| **PCA explained variance** | Fraction of flux variance captured by the retained PCA basis |
| **Aggregate Q²** | Pooled leave-one-out predictive $R^2$ across PCA components |
| **Mean NLPD** | Mean leave-one-out negative log predictive density |
| **Std. residual mean / variance** | Calibration summary of standardised weight residuals |
| **PCA RMSE (median / 95th)** | Flux-space truncation floor from PCA alone |
| **LOO flux RMSE (median / 95th)** | Total leave-one-out reconstruction error after PCA plus GP |
| **Max fractional residual** | Worst pixel-wise relative mismatch across the tested spectra |
| **Tier 1 runtime** | Wall-clock runtime for the benchmark helper |
| **Emulator Accuracy Score (EAS)** | Convenience viewer score combining PCA EV and LOO median RMSE |

NLPD is useful only when comparing runs with the same PCA rank and weight scaling. Across different PCA ranks, the PCA weight scale changes, so Q², RMSE, and visual overlays are safer diagnostics.

The viewer also consumes per-component and per-spectrum arrays such as:

- `loo_rmse_per_comp`
- `q2_per_comp`
- `nlpd_per_comp`
- `loo_std_resid`
- `loo_decorr_resid`
- `pca_per_wl_rmse`
- `loo_per_wl_rmse`

## Key Formulas

Tier 1 is driven by the analytical leave-one-out identities returned by `emu.loo_cv(...)`.

$$
\mu_{-i,k} = w_{i,k} - \frac{[K_k^{-1}\mathbf{w}_k]_i}{[K_k^{-1}]_{ii}}, \quad \sigma^2_{-i,k} = \frac{1}{[K_k^{-1}]_{ii}}
$$

The viewer's convenience score is currently:

$$
\mathrm{EAS} = 100 \times \mathrm{clamp}(\mathrm{PCA\ EV}, 0, 1) \times \max(0, 1 - \mathrm{LOO\ flux\ RMSE}_{\mathrm{median}}).
$$

This is a notebook summary score, not a proper scoring rule. EAS can be low because the PCA basis is inadequate, because GP interpolation is poor, or because LOO flux RMSE is above 1; inspect the component-level diagnostics before treating the score as a diagnosis.

Flux-space reconstruction uses the same PCA inverse transform as the training and inference tools,

$$
f = w \cdot (E \odot \sigma_f) + \mu_f.
$$

## Viewer Diagnostics

The current benchmark viewer exposes these Tier 1 diagnostics when the relevant arrays are available:

- **EAS card** with PCA EV, aggregate Q², and LOO median RMSE
- **summary table** of the scalar metrics
- **per-component charts** for LOO RMSE, Q², and NLPD
- **residual histogram** plus **Q-Q** and **decorrelated Q-Q** plots
- **per-wavelength RMSE** comparing PCA-only and full LOO error
- **worst- and best-reconstructed spectra** panels
- **interactive reconstruction explorer** with original, PCA, and LOO traces plus the propagated ±2σ LOO band
- **cumulative component reconstruction** and per-component weight-error diagnostics during live runs

## Behind The Scenes

`run_tier1(emu, grid_path)` keeps large arrays under the `_arrays` key so they stay available for the live viewer but are excluded from the saved JSON report. Saved reports keep the scalar summaries, while live notebook state can additionally support the interactive explorer, best/worst spectra panels, and reconstruction overlays.

## Troubleshooting

- **EAS is missing**: re-run Tier 1 with the grid path available so flux-space metrics can be computed.
- **Only summary metrics appear in a saved report**: the large live arrays were intentionally not serialised into JSON.
- **LOO error is much larger than PCA error**: the GP interpolation is contributing more error than the PCA truncation floor.
- **The ±2σ band misses the original spectrum**: the LOO variance is probably underestimating uncertainty for that case.

## References

- Bastos, L. S. & O'Hagan, A. (2009). "Diagnostics for Gaussian Process Emulators." *Technometrics*, 51(4), 425–438.
- Rasmussen, C. E. & Williams, C. K. I. (2006). *Gaussian Processes for Machine Learning*. MIT Press. §5.4.2.
- Gneiting, T. & Raftery, A. E. (2007). "Strictly Proper Scoring Rules, Prediction, and Estimation." *JASA*, 102(477), 359–378.
