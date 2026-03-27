# Benchmark Suite — Tier 1 Grid Reconstruction

Tier 1 measures **surrogate fidelity**: how accurately the emulator reproduces spectra at its own training grid points.  These metrics set the floor on emulator precision — no prediction at an untrained point can be more accurate than the emulator's performance on points it was trained on.

---

## Overview

Tier 1 benchmarks decompose the total emulator error into two independent sources:

1. **PCA truncation error** — information lost by projecting high-dimensional spectra onto $K$ PCA components.  This is fixed for a given grid and choice of $K$.
2. **GP interpolation error** — the error introduced by the Gaussian Process when predicting PCA weights at held-out grid points.  This depends on the kernel, hyperparameters, and training optimizer.

All Tier 1 metrics are computed using **analytical Leave-One-Out (LOO) cross-validation** (Rasmussen & Williams 2006, §5.4.2), which predicts each training point from all other points without retraining.

---

## Metrics

### Publishable Scalar Metrics

These are the metrics suitable for inclusion in a paper table.

| Metric | Symbol | Description | Depends on training? |
|--------|--------|-------------|---------------------|
| **PCA explained variance** | — | Fraction of total flux variance captured by $K$ PCA components | No (fixed) |
| **Per-component Q²** | $Q^2_k$ | LOO $R^2$ for each PCA weight component $k$.  $Q^2_k = 1 - \text{MSE}_k / \text{Var}(w_k)$ | Yes |
| **Aggregate Q²** | $Q^2$ | Pooled LOO $R^2$ across all components: $Q^2 = 1 - \sum_k \text{MSE}_k / \sum_k \text{Var}(w_k)$ | Yes |
| **LOO NLPD** | $\overline{\text{NLPD}}$ | Mean Negative Log Predictive Density (proper scoring rule; penalizes both inaccurate means *and* miscalibrated uncertainties) | Yes |
| **LOO flux RMSE** (median, 95th) | — | Per-spectrum RMSE after projecting LOO-predicted weights back to flux space | Yes |
| **PCA flux RMSE** (median, 95th) | — | Per-spectrum RMSE using exact PCA weights (truncation floor) | No (fixed) |
| **Max fractional residual** (LOO) | — | Worst-case relative error across all spectra and wavelengths | Yes |
| **Max fractional residual** (PCA-only) | — | Worst-case PCA truncation error (the hard precision limit) | No (fixed) |
| **Standardized residual statistics** | $\bar{d}$, $s^2_d$ | Mean and variance of $(w_{i,k} - \mu_{-i,k}) / \sigma_{-i,k}$; should be $\approx 0$ and $\approx 1$ for a well-calibrated GP | Yes |

### Internal Convenience Metric

| Metric | Formula | Notes |
|--------|---------|-------|
| **EAS** (Emulator Accuracy Score) | $\text{clamp}(\text{PCA EV}, 0\text{–}1) \times \max(0, 1 - \text{LOO RMSE}_{\text{med}}) \times 100$ | Quick sanity check; not a proper scoring rule — do not use in publications |

---

## Formulas

### LOO Predictive Distribution

For each component $k$ and training point $i$, the leave-one-out posterior is:

$$\mu_{-i,k} = w_{i,k} - \frac{[K_k^{-1}\mathbf{w}_k]_i}{[K_k^{-1}]_{ii}}, \quad \sigma^2_{-i,k} = \frac{1}{[K_k^{-1}]_{ii}}$$

where $K_k$ is the covariance matrix for component $k$ including the $\lambda_\xi$ noise term (Czekala et al. 2015).

### LOO NLPD (Proper Scoring Rule)

$$\text{NLPD}_k = \frac{1}{M}\sum_{i=1}^{M} \left[\frac{1}{2}\log(2\pi\sigma^2_{-i,k}) + \frac{(w_{i,k} - \mu_{-i,k})^2}{2\sigma^2_{-i,k}}\right]$$

Lower NLPD indicates better predictions.  Unlike RMSE, NLPD penalizes both inaccurate means *and* overconfident/underconfident uncertainty estimates (Gneiting & Raftery 2007).

### Per-Component Q²

$$Q^2_k = 1 - \frac{\text{MSE}_k}{\text{Var}(w_k)} = 1 - \frac{\frac{1}{M}\sum_i (w_{i,k} - \mu_{-i,k})^2}{\text{Var}(w_k)}$$

$Q^2_k = 1$ is a perfect predictor; $Q^2_k = 0$ means the GP is no better than predicting the mean; $Q^2_k < 0$ means the GP is actively harmful for that component.

### Flux-Space Reconstruction

LOO-predicted weights are projected back to flux space:

$$\hat{f}_i = \boldsymbol{\mu}_{-i} \cdot (\mathbf{E} \odot \boldsymbol{\sigma}_f) + \boldsymbol{\mu}_f$$

where $\mathbf{E}$ is the eigenspectra matrix, $\boldsymbol{\sigma}_f$ is the per-wavelength standard deviation, and $\boldsymbol{\mu}_f$ is the per-wavelength mean (both computed during `from_grid()`).

### LOO Flux-Space Variance

The per-component LOO variances $\sigma^2_{-i,k}$ are propagated to flux space for confidence bands:

$$\text{Var}(\hat{f}_{i,p}) = \sum_{k=1}^{K} X_{k,p}^2 \, \sigma^2_{-i,k}, \quad X_{k,p} = E_{k,p} \cdot \sigma_{f,p}$$

Components are independent under the GP model, so variances are additive.

---

## Diagnostic Plots

The benchmark viewer displays the following diagnostic figures:

1. **Per-component bar charts** — LOO RMSE, $Q^2_k$, and NLPD for each PCA component, identifying which components are hardest for the GP to model.

2. **Standardized residual histogram** — Distribution of $(w_{i,k} - \mu_{-i,k})/\sigma_{-i,k}$ overlaid with the $N(0,1)$ reference curve.  Departures indicate GP miscalibration.

3. **Q–Q plot** — Quantile-quantile plot of standardised LOO residuals against $N(0,1)$.  Heavy tails or S-curves indicate systematic model misspecification.

4. **Per-wavelength RMSE envelope** — RMSE at each wavelength bin, comparing PCA-only truncation error vs full LOO error.  Reveals where spectral features are destroyed by compression or poorly reconstructed by the GP.

5. **Worst-case spectra** — Original spectrum overlaid with PCA and LOO reconstructions for the 3 worst-reconstructed grid points.

6. **LOO confidence band** — On the interactive spectrum comparison plot, a ±2σ shaded band shows the GP's own flux-space uncertainty for the LOO reconstruction.  The variance is propagated from weight-space to flux-space as $\text{Var}(\hat{f}_p) = \sum_k X_{k,p}^2 \, \sigma^2_{-i,k}$ where $X_{k,p} = E_{k,p} \cdot \sigma_{f,p}$.  A wide band that brackets the truth means the GP "knows" it is uncertain; a narrow band that misses the truth indicates overconfidence.

7. **Cumulative component reconstruction** — A grid of subplots that progressively add PCA components to the reconstruction (subplot $j$ uses components $0 \ldots j$).  Shows the original spectrum (yellow), PCA reconstruction with true weights (blue dashed), and LOO GP reconstruction (red dashed).  Identifies the exact component where the GP weight error first introduces a visible artifact ("ghosting").

8. **Individual component contribution** — Each subplot isolates a single eigenspectrum's effect, plotting $w_j \times X_j$ for both true (PCA) and predicted (LOO) weights.  An optional toggle adds the mean spectrum $\boldsymbol{\mu}_f$ as an offset for context.  Divergence between blue and red in a subplot pinpoints the eigenspectrum encoding the spectral feature the GP fails to predict.

---

## Interpreting Results

| Symptom | Likely cause | Action |
|---------|-------------|--------|
| Low PCA EV (< 0.95) | Too few PCA components | Increase `n_components` or use a finer grid |
| High Q² but high NLPD | GP means are accurate but uncertainties are miscalibrated | Check $\lambda_\xi$; try a different kernel |
| Low Q² for specific components | GP struggles with those weight dimensions | Inspect lengthscales; consider per-component kernel tuning |
| LOO RMSE ≫ PCA RMSE | GP interpolation is the bottleneck | Retrain with a better optimizer (L-BFGS-B or CMA-ES) |
| LOO RMSE ≈ PCA RMSE | GP interpolation is good; PCA truncation is the bottleneck | Add more PCA components |
| Per-wavelength spikes | Specific spectral features lost by PCA | More components, or accept the limitation for those lines |
| $\bar{d} \neq 0$ or $s^2_d \neq 1$ | Systematic GP bias or miscalibrated noise | Re-examine kernel choice and noise model |
| LOO CI band misses the truth (narrow) | GP is overconfident for that spectrum | Check $\lambda_\xi$ noise term; consider per-component noise tuning |
| Ghosting appears at one cumulative step | Single component's GP weight error is large | Inspect that component's lengthscales and Q²; retrain or increase grid density near the affected parameter region |
| Individual component diverges (blue ≠ red) | GP cannot predict that eigenspectrum's weight | The eigenspectrum encodes a sharp spectral feature (e.g. Ly-α); consider more training points sampling that feature |

---

## References

- Bastos, L. S. & O'Hagan, A. (2009). "Diagnostics for Gaussian Process Emulators." *Technometrics*, 51(4), 425–438.
- Rasmussen, C. E. & Williams, C. K. I. (2006). *Gaussian Processes for Machine Learning*. MIT Press. §5.4.2.
- Gneiting, T. & Raftery, A. E. (2007). "Strictly Proper Scoring Rules, Prediction, and Estimation." *JASA*, 102(477), 359–378.
- Higdon, D. et al. (2008). "Computer Model Calibration Using High-Dimensional Output." *JASA*, 103(482), 570–583.
- Czekala, I. et al. (2015). "Constructing a Flexible Likelihood Function for Spectroscopic Inference." *ApJ*, 812, 128.
