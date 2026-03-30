# Inference Tool — Stage 4 MCMC

Posterior exploration with emcee ensemble sampling.

> ← Back to [[Inference Tool]]

---

## Overview

Stage 4 uses the [emcee](https://emcee.readthedocs.io/) affine-invariant ensemble sampler to explore the posterior distribution around the MLE best-fit found in Stage 3.  This provides full uncertainty quantification via marginalised posterior distributions for every free parameter.

---

## Configuration

Before running, three controls set the sampler behaviour:

| Setting | Default | Description |
|---------|---------|-------------|
| **Walkers** | 64 | Number of ensemble walkers.  Should be ≥ 2× the number of active parameters. |
| **Steps** | 2500 | Total MCMC steps per walker. |
| **Burn-in** | 200 | Manual burn-in (steps discarded from the start).  The automatic heuristic may override this if autocorrelation analysis suggests a longer burn-in. |

### Freezing Parameters for MCMC

An additional set of checkboxes lets you **freeze** parameters at their MLE best-fit values.  Frozen parameters are not sampled, reducing the dimensionality of the posterior.

This is particularly useful for nuisance / hyperparameters (GP amplitude, length scale) that are well-constrained by MLE but would slow MCMC convergence if left free.

---

## Sampling Pipeline

### 1. Proposal Ball

Walkers are initialised in a Gaussian ball around the MLE best-fit.  Per-parameter scales are tuned to typical posterior widths:

| Parameter type | Ball scale |
|---------------|------------|
| Grid parameters (e.g. `disk.mdot`) | 0.02 – 0.1 |
| Inclination | 1.0 – 2.0 degrees |
| Av | 0.1 |
| log_scale | 0.5 |
| GP log_amp | 1.0 |
| GP log_ls | 0.5 |

### 2. Sampling

The sampler runs one step at a time inside a marimo progress bar.  The log-probability function evaluates `SpectrumModel.log_likelihood(priors)` at each proposed parameter vector.

### 3. Autocorrelation Analysis

After sampling, emcee's integrated autocorrelation time $\tau_k$ is estimated for each parameter.  This drives automatic burn-in and thinning:

$$\text{burn-in} = \max(\text{manual}, \max_k \tau_k), \quad \text{thin} = \max(1,\, \lfloor 0.3 \cdot \min_k \tau_k \rfloor)$$

If autocorrelation estimation fails (chains too short or unstable), the manual burn-in is used with thin = 1.

### 4. Post-processing

The burnt, thinned chain is converted to an [ArviZ](https://arviz-devs.github.io/arviz/) `InferenceData` object for diagnostics.

---

## Diagnostics

### Raw Chain Trace

Walker traces for all parameters **before** burn-in removal.  Use this to visually check that walkers have converged to a common region and are not stuck in separate modes.

### Burnt Chain Trace

Walker traces **after** applying burn-in and thinning.  The display includes:

- Manual burn-in requested
- Autocorrelation-based burn-in (if available)
- Burn-in actually used (max of the two)
- Thinning factor
- Effective sample count
- Per-parameter autocorrelation times

### Posterior Distributions

ArviZ kernel-density plots for each parameter, showing the marginalised 1D posterior.

### ArviZ Summary Statistics

A table of mean, standard deviation, HDI bounds, ESS, and $\hat{R}$ for every sampled parameter.

### Corner Plot

A [corner](https://corner.readthedocs.io/) plot showing all pairwise 2D marginalised posteriors with 16th/50th/84th percentile contours.  In validation mode, ground-truth values are overlaid as blue crosshairs.

### Best-Fit Model Plot

The model is set to the posterior mean and plotted against the data using Starfish's built-in `model.plot()`, showing the spectrum overlay and residuals.

### Results Table

| Column | Description |
|--------|-------------|
| **Parameter** | Friendly name |
| **Mean** | Posterior mean |
| **Std** | Posterior standard deviation |
| **Median** | Posterior median |
| **Truth** | Ground-truth value (validation mode only) |
| **Δσ** | Offset from truth in units of posterior σ (validation mode only) |

---

## Interpreting Results

| Symptom | Likely cause | Action |
|---------|-------------|--------|
| Walkers stuck in different modes | Multi-modal posterior or poor MLE starting point | Re-run MLE with tighter priors; increase walkers |
| Very high $\tau$ (~nsteps) | Chain has not converged | Increase step count; freeze nuisance params |
| $\hat{R} \gg 1$ | Chains have not mixed | More steps, or reduce dimensionality by freezing parameters |
| Wide posterior on nuisance params | Data does not constrain them | Freeze at MLE values, or use the playground to narrow priors |
| Δσ > 3 on a grid parameter | Inference has missed the truth | Check that priors include the true value; inspect corner plot for degeneracies |
| Banana-shaped contours | Strong parameter degeneracy | Expected for correlated parameters (e.g. `disk.mdot` vs `wind.mdot`); report both marginalised and joint constraints |


## Export for Verification

The inference tool's "Export .pf Template" feature writes a Sirocco parameter file at the posterior-mean values, allowing users to run a full radiative transfer simulation and compare against the emulator prediction.