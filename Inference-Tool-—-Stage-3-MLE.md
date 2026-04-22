# Inference Tool — Stage 3 MLE

Maximum Likelihood Estimation with a choice of three optimisation algorithms.

> ← Back to [[Inference Tool]]

---

## Overview

Stage 3 finds the best-fit parameter vector by minimising the negative log-posterior (NLL).  Three optimisers are available via the **Optimization Method** dropdown:

| Method | Type | Best for |
|--------|------|----------|
| **Nelder-Mead** | Derivative-free simplex | General use; robust default for low-to-moderate dimensions |
| **L-BFGS-B** | Quasi-Newton (gradient-based) | Fast convergence when the likelihood surface is smooth |
| **CMA-ES** | Evolutionary strategy | Complex, multi-modal landscapes; slower but very robust |

The **Max Iterations** control (default 10 000) applies to all methods — for CMA-ES it maps to total function evaluations rather than generations.

---

## Pipeline

### 1. Data Preparation

The observation is cropped to the wavelength range set in Stage 1 and transformed to match the emulator's training scale:

| Transform | Operation |
|-----------|-----------|
| **linear** | No change |
| **log** | $f \to \log_{10}(f)$, with errors propagated as $\sigma_{\log} = \sigma / (f \ln 10)$ |
| **scaled** | $f \to f / \bar{f}$ |

If no `error` column is present, Speculate fits a smooth continuum and assigns a fixed continuum-relative fallback uncertainty at each pixel.  The fallback sigma is kept in native linear-flux units and then propagated through the selected flux transform.

- **User-uploaded spectra:** conservative 5 % of the fitted continuum.
- **Sirocco test-grid spectra:** fixed 2 % of the fitted continuum, calibrated offline with `regression_tests/calibrate_sirocco_sigma.py`.

If an imported observation file carries `sigma_source = synthetic_sirocco_continuum` and has no `error` column, the same fixed 2 % Sirocco fallback is used there as well.

The Sirocco 2 % value is a frozen constant from a one-time offline study; Speculate does not recalculate epsilon during notebook use.

### 2. Model Initialisation

A `SpectrumModel` is constructed from the loaded **Emulator**, the transformed **Spectrum**, initial **grid parameters** from Stage 2 UI values, and initial **global parameters** (Av, GP covariance, and optionally log_scale).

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

### 4. Bounds & Simplex

**All** methods derive box bounds from the priors (uniform → [min, max]; normal → [μ − 4σ, μ + 4σ]).

**Nelder-Mead** additionally constructs a full initial simplex spanning the prior volume:

- For $N$ active parameters the simplex has $N+1$ vertices.
- Each column is populated with evenly spaced points across the prior range (5 % inset from boundaries for uniform priors, ±2σ for normal priors).
- Columns are rolled by their index so rows are offset, ensuring the simplex has full rank.

**L-BFGS-B** and **CMA-ES** start from the current model parameter vector and rely on the box bounds for constraint enforcement.

### 5. log_scale Bootstrapping

If `log_scale` is a free parameter:

- **Nelder-Mead**: the model is evaluated at every simplex vertex to auto-calculate the optimal flux normalisation, replacing the prior-based value with a data-driven estimate.
- **L-BFGS-B / CMA-ES**: a single evaluation at the starting point bootstraps `log_scale`.

### 6. Optimisation

A callback fires every 50 iterations, updating the marimo spinner with the current iteration count, best NLL, and elapsed time.

#### Nelder-Mead (default)

```
method   = "Nelder-Mead"
adaptive = True
initial_simplex = <prior-spanning simplex>
```

The classic simplex algorithm with the `adaptive` flag for improved performance in higher dimensions.  No gradients required.

#### L-BFGS-B

```
method = "L-BFGS-B"
bounds = <box bounds from priors>
ftol   = 1e-15
gtol   = 1e-12
eps    = 1e-5   (finite-difference step)
```

Quasi-Newton method using limited-memory BFGS with box constraints.  Gradients are approximated via finite differences.  Converges quickly on smooth likelihoods.

#### CMA-ES

```
sigma0   = 0.5
bounds   = <box bounds from priors>
maxfevals = <max_iter>
tolfun   = 1e-8
```

Covariance Matrix Adaptation Evolution Strategy — a population-based, derivative-free optimiser.  Each generation proposes a population of candidate solutions; the best are used to update the search distribution.  Requires the `cma` Python package (`pip install cma`).

### 7. Output

On completion, Stage 3 stores the fitted `SpectrumModel` and prior dictionary in reactive state for Stage 4.  The UI displays:

- **Best-fit parameter table** — fitted values, with ground-truth comparison (Δ) in validation mode
- **Global parameter values** — Av, log_scale, log_amp, log_ls
- **NLL convergence curve** — raw NLL trace (green) overlaid with rolling minimum (red), with the initial 15 % of iterations cropped from the y-axis for better scaling
- **Model fit plot** — Starfish's built-in model overlay and residual panel

---

## Which Optimiser Should I Use?

| Scenario | Recommendation |
|----------|---------------|
| First run / general exploration | **Nelder-Mead** — robust, no extra dependencies |
| Smooth likelihood, many free params | **L-BFGS-B** — significantly faster convergence |
| Multi-modal or very noisy likelihood | **CMA-ES** — explores the landscape more thoroughly |
| Quick sanity check | **L-BFGS-B** with low max iterations |

You can run Stage 3 multiple times with different optimisers to compare results.

---

## Troubleshooting

| Symptom | Likely cause | Action |
|---------|-------------|--------|
| NLL does not decrease | Priors too wide; optimiser lost in flat likelihood | Use the playground to narrow nuisance priors |
| NLL oscillates wildly | Poor initial simplex or multi-modal posterior | Try CMA-ES, or fix GP parameters |
| Converges to wrong minimum | Local minimum in high-dimensional space | Try CMA-ES, or fix some parameters then re-run |
| Very slow convergence | Too many free parameters | Fix nuisance params at playground values, or switch to L-BFGS-B |
| `log_scale (auto)` in results | log_scale was auto-calculated, not optimised | Set log_scale free in Stage 2 |
| `ImportError: cma` | CMA-ES package not installed | `pip install cma` |
