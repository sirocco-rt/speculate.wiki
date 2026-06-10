# Inference Tool — Stage 3 MLE

Find the maximum-likelihood point with a multi-restart optimiser before launching MCMC.

> ← Back to [[Inference Tool]]

---

## Overview

Stage 3 takes the priors and parameter assignments from Stage 2 and
searches for the maximum-likelihood point. The default optimiser is
**CMA-ES** with **10 000** maximum iterations and **3** restarts; the
result is stored together with the active priors and frozen-parameter
set, ready for Stage 4. Reusing the Stage 1 wavelength window and flux
transform guarantees that the likelihood surface seen here is identical
to the one MCMC will sample.

The stage understands three optimisation strategies — CMA-ES,
Nelder-Mead, and L-BFGS-B — each appropriate for different problem
sizes and surfaces. CMA-ES is the recommended default because it is
robust to multi-modal likelihood surfaces; Nelder-Mead is useful for
smaller dimensions, and L-BFGS-B is fastest on smooth bounded surfaces.

## Controls

| Method | Type | Best for |
|--------|------|----------|
| **CMA-ES** | Evolutionary strategy | Current recommended default for broad search and higher-dimensional fits |
| **Nelder-Mead** | Derivative-free simplex | Useful for lower-dimensional fits and simplex-based local search |
| **L-BFGS-B** | Quasi-Newton (finite-difference gradient) | Useful when the surface is smooth enough for bounded gradient-based search |

Additional Stage 3 controls are:

| Control | Current default | What it does |
|---------|-----------------|---------------|
| **Max Iterations** | 10000 | Sets the iteration or evaluation budget |
| **Restarts** | 3 | Runs the optimiser from multiple starting points and keeps the best result |
| **Run MLE** | — | Starts the fit and stores the result for Stage 4 |
| **Export to Parameter Playground** | appears after MLE | Copies the MLE best-fit values into the Stage 2 Parameter Playground sliders and refreshes the displayed spectrum |
| **Show ground-truth emulator spectrum** | off | Appears below the model-fit plot for Test Grid validation runs; toggles an emulator spectrum evaluated at the known lookup-table truth |

## Data Preparation

Before optimisation begins, Stage 3:

1. crops the observation to the Stage 1 wavelength window
2. transforms fluxes to `linear`, `log`, or `continuum-normalised`
3. propagates the uncertainty column, or builds the current fallback sigma when no `error` column exists
4. constructs a `Spectrum` object from the transformed fluxes and sigmas

The current fallback behaviour is:

- uploaded observations use the continuum-based default uncertainty
- synthetic Sirocco validation spectra use the fixed `synthetic_sirocco_continuum` path

## Priors And Frozen Parameters

Stage 3 translates the Stage 2 UI state into a `SpectrumModel` plus a dictionary of frozen `scipy.stats` priors.

| Parameter type | Current prior behaviour |
|---------------|------------------------|
| Free grid parameter | Uniform between Stage 2 min and max |
| Free `Av` | Uniform |
| Free Distance | Normal in backend `log_scale`, converted from the Stage 2 distance centre and uncertainty |
| Free `log_amp` | Normal, centred on the observational variance with a width derived from the UI range |
| Free `log_ls` | Uniform |
| Free `cheb_1` | Uniform |
| Fixed parameter | Set directly on the model and removed from optimisation |

If both GP nuisance parameters are fixed, Stage 3 freezes the whole `global_cov` group on the model.

## Optimisation Strategy

Stage 3 derives a bounded search region from the active priors, then builds starting points for the chosen optimiser.

### Shared Behaviour

- Grid-parameter proposals outside the emulator training bounds are assigned a large penalty before the expensive likelihood evaluation.
- The first starting point comes from the current model vector.
- Additional restart starting points are drawn uniformly inside the derived bounds.
- Distance is converted to backend `log_scale` before model construction; no observation-to-model flux-ratio bootstrap is applied.
- GP covariance hyperparameters are free by default. `log_amp` starts from the observational variance rather than midpoint model residuals. During MLE, the optimiser uses the shared GP guard also used by Tier 2: `global_cov:log_amp` is hard-bounded to centre −3.2σ / +1.6σ of its Normal prior (−8/+4 at the default σ = 2.5) so the covariance cannot absorb an obviously poor fit by expanding by many orders of magnitude. All three optimisers — CMA-ES, Nelder-Mead, and L-BFGS-B — enforce these box constraints. If the fitted `log_amp` lands on its upper bound, the results panel raises a warning that the GP variance ceiling is limiting how much mismatch the covariance can absorb.
- Stage 3 shows a GP covariance warning when the fitted GP variance is more than ten times the residual variance or when `log_ls` lands on its upper prior bound.
- The notebook keeps the best result across all restarts.

### Nelder-Mead

- Uses a prior-spanning initial simplex on the first restart.
- Recomputes an adaptive simplex around later random restart points.
- Bootstraps `log_scale` at each simplex vertex when that parameter is active.

### L-BFGS-B

- Uses the prior-derived box bounds directly.
- Uses finite-difference gradients through SciPy's bounded optimiser.

### CMA-ES

- Uses the same prior-derived bounds.
- Requires the optional `cma` package to be installed.
- Is the current UI default because it is more robust to harder likelihood surfaces.

The progress spinner updates every 50 evaluations with the current restart number, evaluation count, best NLL, and elapsed time.

## Outputs

Stage 3 currently produces:

- a best-fit parameter table, with truth deltas in validation mode
- a global-parameter summary
- an accordion table of the best fitted parameters from each MLE restart, with restarts as columns and parameters as rows
- a **See in Parameter Playground** button that resets the Stage 2 playground sliders to the MLE best-fit point
- an NLL history plot
- a model-versus-data fit view, with the fitted emulator legend labelled by its NLL
- in Test Grid validation mode, an optional ground-truth emulator overlay whose legend label also reports its NLL
- reactive state for Stage 4 MCMC

## Which Optimiser Should I Use?

| Situation | Practical default |
|-----------|-------------------|
| General first run | **CMA-ES** |
| Lower-dimensional local search | **Nelder-Mead** |
| Smooth bounded surface and you want speed | **L-BFGS-B** |

## Troubleshooting

| Symptom | Likely cause | Action |
|---------|-------------|--------|
| NLL barely changes | Priors are too broad or the optimiser is exploring a flat region | Tighten priors in Stage 2 or reduce free nuisance parameters |
| Restarts land on very different minima | The surface is probably multi-modal | Prefer CMA-ES and compare the resulting fits carefully |
| Optimisation is slow | Too many free parameters or a difficult search surface | Freeze weakly constrained parameters or try L-BFGS-B on a smoother setup |
| The MLE button asks you to confirm Distance | Stage 2 still has an unacknowledged distance prior | Enter the target distance and uncertainty, then tick the confirmation checkbox |
| `ImportError: cma` | CMA-ES package not installed | `pip install cma` |
