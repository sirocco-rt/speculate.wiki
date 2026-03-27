# Inference Tool — Stage 3 MLE

Maximum Likelihood Estimation via Nelder-Mead simplex optimisation.

> ← Back to [[Inference Tool]]

---

## Overview

Stage 3 finds the best-fit parameter vector by minimising the negative log-posterior (NLL) using the **adaptive Nelder-Mead** simplex method (`scipy.optimize.minimize`).  This provides a point estimate and a good starting position for MCMC in Stage 4.

---

## Pipeline

### 1. Data Preparation

The observation is cropped to the wavelength range set in Stage 1 and transformed to match the emulator's training scale:

| Transform | Operation |
|-----------|-----------|
| **linear** | No change |
| **log** | $f \to \log_{10}(f)$, with errors propagated as $\sigma_{\log} = \sigma / (f \ln 10)$ |
| **scaled** | $f \to f / \bar{f}$ |

If no `error` column is present, a 5 % fractional uncertainty is assumed.  Sigmas are floored at 1 % of the absolute flux to prevent division-by-zero in the likelihood.

### 2. Model Initialisation

A `SpectrumModel` is constructed from:

- The loaded **Emulator** (PCA + GP spectral model)
- The transformed **Spectrum** (wavelength, flux, sigma)
- Initial **grid parameters** from the Stage 2 UI values
- Initial **global parameters** (Av, GP covariance, and optionally log_scale)

### 3. Prior Construction

Stage 2's UI state is translated into frozen `scipy.stats` distributions:

| Parameter type | Prior | scipy object |
|---------------|-------|-------------|
| Free grid parameter | Uniform(min, max) | `stats.uniform(loc=min, scale=max−min)` |
| Free Av | Uniform(min, max) | `stats.uniform(loc, scale)` |
| Free log_scale | Uniform(min, max) | `stats.uniform(loc, scale)` |
| Free log_amp | Normal(centre, σ) | `stats.norm(loc=centre, scale=σ)` where σ = range/4 |
| Free log_ls | Uniform(min, max) | `stats.uniform(loc, scale)` |
| Fixed parameter | — | Parameter frozen on the model; excluded from optimisation |

### 4. Initial Simplex Construction

Rather than starting from a single point, the optimiser begins with a **full simplex** spanning the prior volume:

- For $N$ active parameters, the simplex has $N+1$ vertices.
- Each column is populated with evenly spaced points across the prior range (5 % inset from boundaries for uniform priors, ±2σ for normal priors).
- Columns are rolled by their index so rows are offset from each other, ensuring the simplex has full rank.

### 5. log_scale Bootstrapping

If `log_scale` is a free parameter, the model is evaluated at each simplex vertex to auto-calculate the optimal flux normalisation.  This replaces the prior-based log_scale value with a data-driven estimate at each vertex, giving the optimiser a significant head start.

### 6. Optimisation

The NLL is minimised with adaptive Nelder-Mead:

```
maxiter  = 10,000
adaptive = True
```

A callback fires every 50 iterations, updating the marimo spinner with the current iteration count, best NLL, and elapsed time.

### 7. Output

On completion, Stage 3 stores the fitted `SpectrumModel` and prior dictionary in reactive state for Stage 4.  The UI displays:

- **Best-fit parameter table** — fitted values, with ground-truth comparison (Δ) when in validation mode
- **Global parameter values** — Av, log_scale, log_amp, log_ls
- **NLL convergence curve** — raw NLL trace (green) overlaid with rolling minimum (red), with the initial 15 % of iterations cropped from the y-axis for better scaling
- **Model fit plot** — Starfish's built-in model overlay and residual panel

---

## Troubleshooting

| Symptom | Likely cause | Action |
|---------|-------------|--------|
| NLL does not decrease | Priors too wide; optimiser lost in flat likelihood | Use the playground to narrow nuisance priors |
| NLL oscillates wildly | Poor initial simplex or multi-modal posterior | Check that log_scale bootstrapping succeeded; try fixing GP parameters |
| Converges to wrong minimum | Local minimum in high-dimensional space | Fix some parameters (e.g. Av = 0 if extinction is unlikely), then re-run |
| Very slow convergence | Too many free parameters | Fix nuisance params at playground values for an initial run, then free them |
| `log_scale (auto)` in results | log_scale was auto-calculated, not optimised | Set log_scale free in Stage 2 if you want it optimised |
