# Quick Fit

Train or load a lightweight spectral surrogate, then run a fast χ² fit without the full GP-plus-MCMC workflow.

---

## Overview

Quick Fit is the streamlined fitting path through Speculate. Instead of
the Gaussian-process emulator that powers the [[Inference Tool]], it
builds either a feed-forward neural-network surrogate (single or
3-member ensemble) or a per-PCA-component `RegularGridInterpolator` on
top of the same PCA decomposition. The fit itself is a chi-squared
minimisation with a small nuisance set (extinction, log scaling,
optional Chebyshev tilt) and no GP residual term.

The trade-off is intentional: training and inference are minutes rather
than hours, but uncertainties come from ensemble spread rather than a
full posterior. Quick Fit is the right choice for grid exploration,
first-look fits, or hosted use on the HuggingFace Space; the [[Inference
Tool]] is the right choice for publication-quality posteriors.

The workflow is four self-contained stages:

1. **[[Quick Fit — Stage 1 Grid Selection & Configuration]]** — either
   load a pretrained model, or pick a Sirocco grid and configure
   wavelength range, flux scale, smoothing, PCA size, and surrogate
   type.
2. **[[Quick Fit — Stage 2 Model Training]]** — PCA-reduce the grid and
   train the chosen surrogate (with optional Optuna hyperparameter
   search for neural networks).
3. **[[Quick Fit — Stage 3 Inference]]** — load an observation or
   test-grid validation spectrum, configure parameters, and run χ² MLE
   with CMA-ES, Nelder-Mead, or L-BFGS-B.
4. **[[Quick Fit — Stage 4 Results & Export]]** — review the spectrum
   overlay and residuals, then export to CSV / JSON / `.pf`.

## Availability

| Mode | Quick Fit can |
|------|---------------|
| **Local install** | Train new surrogates and run inference |
| **HuggingFace Space** | Auto-cache pre-trained Quick Fit surrogates and run inference only |

On the hosted Space, Quick Fit checks `Grid-Emulator_Files/` for the curated
pre-trained models. If any are missing, it downloads the small Quick Fit model
files from the configured CV and AGN emulator repositories before showing the
usual model selector.

## Quick Fit vs. The Inference Tool

|  | Quick Fit | [[Inference Tool]] |
|--|-----------|--------------------|
| **Surrogate** | Neural network or linear grid interpolant on PCA weights | Gaussian process on PCA weights |
| **Training cost** | Minutes | Substantially longer |
| **Fit method** | χ² MLE (CMA-ES / Nelder-Mead / L-BFGS-B) | MLE plus `emcee` MCMC |
| **Uncertainty** | Ensemble spread (NN ensembles only) | Full posterior with ArviZ + corner plots |
| **GP residual term** | No | Yes (`global_cov:log_amp`, `log_ls`) |
| **Best for** | Quick exploration, hosted use, narrowing parameter space | Publication-quality posteriors, validation against truth |

> Use Quick Fit to bracket a region of parameter space, then re-run the
> [[Inference Tool]] there for a publication-quality posterior.

## References

- `speculate_quick_fit.py` — full marimo notebook driving the tool.
- [[Training Tool]] — GP equivalent for the [[Inference Tool]].
