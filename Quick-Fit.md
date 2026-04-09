# Quick Fit

Lightweight neural-network ensemble (or grid interpolation) emulator with chi-squared MLE fitting.

---

Quick Fit provides a self-contained pipeline for building a fast spectral emulator directly from a Sirocco parameter grid and immediately fitting it to an observed spectrum.  Unlike the main [[Training Tool]] → [[Inference Tool]] workflow — which uses Gaussian Process emulators and full MCMC posterior exploration — Quick Fit is designed for rapid turnaround: train a model in minutes, get best-fit parameters in seconds.

The workflow proceeds through four stages:

1. **Stage 1 — Grid Selection & Configuration** — Select a raw Sirocco grid, choose parameters, set the wavelength range, flux transform, and PCA components.
2. **Stage 2 — Model Training** — Decompose the grid spectra via PCA, then train an NN ensemble (Optuna-tuned) or linear grid interpolator on the PCA weights.
3. **Stage 3 — Inference** — Load a trained Quick Fit model, load an observation, configure parameter priors, and run chi-squared MLE.
4. **Stage 4 — Results & Export** — Inspect the best-fit overlay, residuals, and parameter uncertainties; export to CSV/JSON/PF.

### When to use Quick Fit vs the full Inference Tool

| | Quick Fit | Inference Tool |
|--|-----------|----------------|
| **Emulator** | NN ensemble or grid interpolation | Gaussian Process |
| **Training time** | Minutes | Longer (GP hyperparameter optimisation) |
| **Fitting method** | Chi-squared MLE (Nelder-Mead / L-BFGS-B / CMA-ES) | MLE + MCMC posterior sampling |
| **Uncertainty** | Ensemble spread | Full posterior (corner plots, ArviZ) |
| **GP residual correction** | No | Yes (`log_amp`, `log_ls`) |
| **Best for** | Quick exploration, large grids, initial parameter estimates | Publication-quality posteriors, model comparison |

> **Tip:** Quick Fit is ideal for quickly narrowing down the parameter space before running a full MCMC analysis with the [[Inference Tool]].

### Sub-pages

- **[[Quick Fit — Stage 1 Grid Selection & Configuration]]** — Grid/parameter selection, wavelength range, flux transform, PCA, model type
- **[[Quick Fit — Stage 2 Model Training]]** — PCA decomposition, Optuna hyperparameter search, NN ensemble / grid interpolation training, model export
- **[[Quick Fit — Stage 3 Inference]]** — Pre-trained model loading, observation input, parameter configuration, chi-squared MLE
- **[[Quick Fit — Stage 4 Results & Export]]** — Spectrum overlay, residuals, parameter summary table, CSV/JSON/PF export
