# Inference Tool — Stage 4 MCMC

Sample the posterior around the MLE solution with `emcee`, then assess convergence and produce summary diagnostics.

> ← Back to [[Inference Tool]]

---

## Overview

Stage 4 takes the Stage 3 best-fit point as the initial walker centre
and runs an `emcee` ensemble sampler with a weighted proposal mix
(`DEMove` weight 0.8, `DESnookerMove` weight 0.2) chosen for robustness
on multi-modal and weakly identified directions. The defaults — **64
walkers**, **2500 steps**, and a **500-step** minimum burn-in floor —
are a balance between coverage and runtime; effective burn-in and
thinning are then chosen automatically from the per-parameter
autocorrelation times where they can be estimated.

Walkers are initialised in a truncated-normal ball around the MLE
point, with width `0.15 × prior width` for Uniform priors or the prior
standard deviation for Normal priors, and proposals outside the
emulator grid are rejected before evaluating the likelihood. The
resulting chain feeds the diagnostic plots and the [[Inference Tool —
Export Results]] stage.

If Stage 3 added fixed local covariance kernels, those kernels remain in
the `SpectrumModel` covariance during MCMC but are frozen. They affect the
likelihood and residual uncertainty bands, but they are not sampled as extra
posterior dimensions.

## Controls

| Control | Current default | What it does |
|---------|-----------------|---------------|
| **Walkers** | 64 | Sets the number of ensemble walkers |
| **Steps** | 2500 | Sets the total number of MCMC steps per walker |
| **Min Burn-in (floor)** | 500 | Sets the manual burn-in floor before autocorrelation-based adjustment |
| **Freeze Parameters for MCMC** | off by default | Holds selected parameters at their Stage 3 best-fit values |
| **Report posterior means / medians** | off (median) | Selects the parameter summary used in tables, plots, Playground and exports without rerunning MCMC |
| **Export to Parameter Playground** | appears after MCMC | Copies the selected mean or median parameter values into the Stage 2 Parameter Playground sliders |

## Sampling Pipeline

1. **Apply the Stage 4 freeze choices** to the fitted model.
2. **Initialise walkers** in a truncated-normal ball around the MLE point.
3. **Reject proposals outside the emulator grid** before evaluating the likelihood.
4. **Sample with `emcee.EnsembleSampler`** using:
	- `DEMove` with weight 0.8
	- `DESnookerMove` with weight 0.2
5. **Estimate autocorrelation times** and choose burn-in and thinning.
6. **Build diagnostics** with ArviZ and corner plots.

## Proposal Initialisation

The initial walker ball is not hard-coded per parameter type.

- For parameters with a Normal-family prior, the sampler uses the prior's own standard deviation.
- For Distance, it uses half the central 68.27% interval width in `log_scale`. This finite starting spread does not approximate or truncate the exact positive-distance prior used during sampling.
- For other priors, the current notebook uses

$$
\sigma = 0.15 \times (\text{prior width}).
$$

The draws are truncated to stay inside the current prior support.

## Burn-In And Thinning

If autocorrelation estimation succeeds, the notebook uses:

$$
b = \max\left(b_{floor},\; 2\max_k \tau_k\right),
\qquad
s = \max\left(1,\; \lfloor 0.3\min_k \tau_k \rfloor\right).
$$

Here `b` is the burn-in used and `s` is the thinning factor.

If autocorrelation estimation fails, the manual burn-in floor is used and thinning falls back to 1.

## Diagnostics

Stage 4 currently builds:

- a **raw trace plot** before burn-in removal
- a **post-burn trace plot** after burn-in and thinning
- **ArviZ summary statistics**
- **posterior plots**
- **corner plots** with optional truth markers in validation mode. When prior
  ranges and/or nuisance terms are present the corner plot is shown as tabs:
  **Posterior (Auto Range)**, **Full Prior Range**, and **Marginalised** copies
  of each. The marginalised tabs hide the GP covariance and Chebyshev nuisance
  terms (still sampled, just not displayed) so the cornerplot shows only the
  physical grid parameters plus Av and Distance.
- a **spectrum view** evaluated at the selected posterior mean or median parameters
- an optional solid purple **Sirocco Model** overlay after using **Run Sirocco Model** in the export controls
- a **results table** with the selected centre, posterior standard deviation, and separate 16th/84th percentile bounds
- an **Export to Parameter Playground** button that loads the selected summary point into the Stage 2 playground sliders

The notebook also reports the final burn-in used, thinning factor, effective sample count, and per-parameter autocorrelation times when available.

## Choosing Mean Or Median

The **Report posterior means / medians** switch applies one choice to the
parameter table, posterior and corner markers, spectrum and residuals, offsets
from known truth, Parameter Playground, and exports. Its label follows the active
setting: **Report posterior medians** when off (the default), or **Report posterior
means** when on. Both model spectra are cached after sampling; changing the
switch updates completed results without running MCMC or Sirocco.

Summaries use the displayed coordinates. Distance is computed for each retained
draw in **parsecs**, then averaged or median-combined; the chosen distance is
converted back to `log_scale` for the model. A grid axis labelled as a logarithm
stays in log coordinates. Thus, a mean on a log axis is not an arithmetic mean
in the corresponding physical units. The displayed spectrum is a model at the
chosen parameter vector, not an average of spectra across posterior draws.

Corner titles name the chosen centre and show the unchanged **16th–84th
percentile interval**. These bounds need not be symmetric about the mean or
median. The results table's `Δ/SD` uses the selected centre and the posterior
standard deviation. ArviZ keeps the same standard deviation, HDI bounds and convergence diagnostics
in either mode; its point-estimate and Monte Carlo error columns follow the
selected mean or median.

A Sirocco overlay is shown only for the parameter vector and MCMC run that
produced it. After changing the summary, use **Run Sirocco Model** to obtain a
matching comparison. Switching back restores the retained overlay if it still
matches. If a model cannot be evaluated at one summary, that model is reported
as unavailable; the other summary is never substituted.

## Behind The Scenes

The log-probability evaluation calls `SpectrumModel.log_likelihood(priors)`. In the current implementation the relative log-likelihood is

$$
\log \mathcal{L} = -\frac{1}{2}\left(\log \det C + r^\top C^{-1} r\right),
$$

with the constant $-n\log(2\pi)/2$ omitted because it does not affect optimisation or sampling for a fixed observation.

The covariance matrix can contain observational uncertainty, propagated
emulator uncertainty, the fitted global covariance term, and, when Stage 2
enabled them and Stage 3 accepted them, fixed local covariance kernels. The
local kernels are deliberately frozen before MCMC to keep the
posterior dimension manageable.

## Troubleshooting

- **Walkers leave the useful region**: tighten the Stage 2 priors or freeze weakly constrained nuisance parameters.
- **Autocorrelation times are invalid**: increase the total step count or reduce the sampled dimensionality.
- **You see very few effective samples**: the chain is probably too short after burn-in and thinning.
- **A parameter should stay fixed during posterior sampling**: freeze it here instead of rebuilding the Stage 3 model.
