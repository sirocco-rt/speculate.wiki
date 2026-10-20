# Benchmark Suite — Tier 2 Parameter Recovery

Measure whether the full inference workflow can recover parameters of held-out synthetic spectra with known truth.

> ← Back to [[Benchmark Suite]]

---

## Overview

Tier 2 is the end-to-end recovery test. For each held-out test-grid
spectrum it loads the spectrum, extracts the ground-truth parameters
from the lookup metadata, runs the full MLE plus `emcee` MCMC pipeline,
stores spectrum overlays for the MLE optimum and both MCMC parameter summaries
(mean and median), and aggregates the selected summary errors, posterior coverage,
posterior shrinkage, and CRPS into a per-parameter summary. Failed fits
and non-converged MCMC runs are recorded with stage-level diagnostics
rather than suppressed.

Use Tier 2 when a Tier 1 result looks acceptable and you need to
confirm that the rest of the inference workflow — priors, MLE search,
MCMC sampler — actually delivers calibrated posteriors at
training-equivalent resolution.

Tier 2 synthetic spectra use the emulator's 100 pc reference normalisation.
Distance is therefore fixed at exactly 100 pc for both MLE and MCMC, which
corresponds to backend `log_scale = 0` with `SpectrumModel(norm=True)`.

Synthetic Tier 2 spectra carry no extinction, share the reference distance,
and contain no continuum-tilt systematic. **Av**, **Distance**, and `cheb_1`
therefore default to **frozen** during both MLE and MCMC. `cheb_1` remains an
editable freeze setting for users testing a different policy, as do the GP
covariance terms (`global_cov:log_amp`, `global_cov:log_ls`).

The inclination control is a multi-select containing only viewing angles inside
the selected emulator's support. Tier 2 still evaluates one spectrum per test
model: selected inclinations are assigned in a deterministic round-robin so
their counts remain balanced without random selection or stored seeds. For a
mid-inclination emulator this prevents an unsupported \(85^\circ\) truth from
being included.

Tier 2 defaults to 64 walkers, 5,000 MCMC steps, and a 500-step burn-in cap.
When an integrated autocorrelation time can be estimated, the retained chain
starts after the smaller of 500 steps and twice the largest autocorrelation
time. If autocorrelation time is unavailable, the full 500-step fallback is
used.

The Tier 2 GP covariance amplitude is centred from the propagated
observational uncertainty on the emulator flux scale. The MLE optimiser also uses a conservative
upper bound on `global_cov:log_amp` relative to that uncertainty-derived centre
(+1.6 prior sigmas above the centre, i.e. +4 at the default prior width).

Fixed local covariance kernels are deliberately disabled for Tier 2
test-grid spectra. Tier 2 is a controlled truth-recovery test, so structured
residuals should remain visible as emulator/model diagnostics rather than being
absorbed by extra local covariance terms.

## Choosing The Parameter Summary

The viewer's **Report posterior means / medians** switch sits below the
**MCMC steps (Tier 2/3)** slider and controls Tier 2 and Tier 3 together. Its label
follows the active setting: **Report posterior medians** when off (the default),
or **Report posterior means** when on. It updates the tables, corner markers,
spectrum/residuals, `Δ/SD`, parameter RMSE and bias, and report-comparison RMSE
plots. It reuses retained samples and cached spectra, so no fit is rerun.

Coverage, CRPS, posterior SD, shrinkage, sampler diagnostics and credible
interval bounds describe the distribution and keep their definitions.
Corner titles show the selected centre beside the 16th–84th percentile bounds;
these are equal-tailed intervals, not highest-density intervals.

Use **Save report with selected summary** to write a new JSON report retaining
both caches and the current selection. Loading it restores that selection.
Automatic reports from a fresh benchmark initially use median. Older reports
without a saved selection open with means, preserving their original Tier 2
aggregate scores.

## Current Metrics

| Metric | Scope | Description |
|--------|-------|-------------|
| **RMSE** | Per parameter | Root-mean-square error of the selected posterior centres versus truth |
| **Bias** | Per parameter | Mean signed offset of the selected posterior centres versus truth |
| **CRPS** | Per parameter | Continuous Ranked Probability Score computed from posterior samples |
| **Shrinkage** | Per parameter | Relative posterior narrowing compared with the Uniform prior width |
| **Coverage @ 68%, 95%, 99.7%** | Per parameter | Direct equal-tail counts, fractions, and 95% Wilson intervals |
| **Coverage curve** | Per parameter | PP-style coverage values across many nominal credibility levels |

The all-run coverage and PP plot include every posterior-bearing case and are
the primary Tier 2 result. The table and PP-plot tabs also provide a
converged-only view as supplementary context; difficult flagged cases are not
removed from the headline result.

The tier summary tracks how many spectra were processed, how many failed, and
how many MCMC runs were flagged. A run passes the sampler diagnostic only when
every parameter has a finite positive integrated autocorrelation time, the
chain spans at least 50 autocorrelation times, and the autocorrelation-adjusted
effective sample size is at least 100. `emcee` walkers within one ensemble are
coupled, so Tier 2 does not treat walkers as independent chains and does not
report walker-based \(\hat R\).

## Parameter Transform Notes

Ground truth and posterior samples are compared in the grid coordinates shown
by the parameter labels. Log-labelled axes remain logarithmic, and ratios
remain ratios. Physical Sirocco units are recovered when writing a `.pf` file;
that conversion does not redefine the plotted posterior centre. Distance, when
shown, is summarised in pc after transforming each draw.

## Outputs

Tier 2 reports currently carry:

- per-spectrum fit summaries
- aggregate metric tables by parameter
- direct coverage counts and 95% Wilson intervals for all runs and converged runs
- failure counts and a `failure_log` with the failed stage, error message, and traceback
- convergence counts, per-parameter autocorrelation times, effective sample
  sizes, posterior-mean Monte Carlo standard errors, acceptance fractions, and
  machine-readable diagnostic reasons
- serialised posterior payloads when the report is saved with them included, including samples, labels, summaries, full chains, MLE fit spectra, both MCMC summary spectra, their parameter vectors, and likelihood diagnostics when available

The likelihood diagnostics include `gp_covariance_warning` and a nested
`global_covariance_diagnostics` object. The warning is raised when the fitted
GP variance is more than ten times the residual variance, when `log_amp` is
pinned against its upper optimizer bound (`log_amp_at_upper_bound`), or when
`log_ls` sits on the upper edge of its prior range. These flags identify fits
where the GP covariance may be explaining away a poor spectrum match.

## Spectrum Fit Plots

The Tier 2 per-spectrum explorer shows a **Spectrum Fits** panel when the
active run includes saved spectral overlays. New reports store the MLE state and both MCMC summary states:

| Tab | Meaning |
|-----|---------|
| **MLE Objective Optimum** | The emulated spectrum evaluated at the optimizer result returned by the MLE stage. This is the state tied to the reported MLE negative log-likelihood. |
| **MCMC Posterior Mean / Median** | The emulator evaluated at the selected parameter summary. The tab label follows the switch. This can differ visibly from the MLE optimum. |

Keeping these states separate is important because the MLE objective and the
MCMC posterior summary are not guaranteed to identify the same spectrum. A
visually better posterior-summary overlay does not necessarily have the same
negative log-likelihood as the MLE optimum, and a poor posterior-summary overlay
should not be interpreted as the optimizer's best point without checking the
MLE tab.

Saved checkpoints and reports produced after this change may include the
following diagnostic payloads:

- `mle_bestfit_spec` and `mle_likelihood_diagnostics`
- `posterior_models`, with separate mean and median parameter vectors, spectra and diagnostics
- `display_summary`, `internal_labels`, and summary-coordinate/version metadata
- aggregate `point_metrics` for both statistics; mean aliases are retained for older consumers

Older reports can still summarise retained draws, but a missing model cache is
reported as unavailable. An old mean curve is never labelled as a median curve.
Legacy aggregate median scores without retained metrics are unavailable. Old
partial checkpoints without the new summary convention are not reused in a
new run. Existing complete reports remain readable.

## Corner Plot Views

The per-spectrum corner plot is shown as tabs. **Posterior (Auto Range)** and
**Full Prior Range** display every sampled parameter; the matching
**Marginalised (Auto Range)** and **Marginalised (Full Prior Range)** tabs hide
the sampled GP covariance nuisance terms (`GP log_amp`, `GP log_ls`). These
terms still contribute to the fit and are only removed from the displayed
cornerplot so the physical grid parameters are easier to read. `cheb_1`, Av,
and Distance do not appear when left at their frozen defaults. The marginalised
tabs appear when at least one nuisance term was varied.

## Cornerplot Data Export

The Tier 2 per-spectrum posterior explorer includes an **Export Cornerplot Data** button. It exports every available Tier 2 posterior in the active benchmark result, not only the spectrum currently selected by the slider. The number of exported datasets therefore matches the number of spectra with valid posterior payloads in the benchmark result.

Each exported dataset contains:

- retained post-burn, post-thin MCMC samples
- displayed parameter labels and stable sample-column mappings
- ground-truth values aligned to the cornerplot columns
- prior ranges used by the full-prior-range corner view when available
- posterior summary statistics, convergence state, spectrum filename, run number, inclination, burn-in, and freeze settings
- the selected statistic and displayed-coordinate convention
- cornerplot settings such as quantiles, contour levels, title format, and truth-line styling

Bundle pattern:

```text
exports/benchmark_tier2_cornerplots_YYYYMMDD_HHMMSS/
	manifest.json
	001_tier2_run0/
		samples.csv
		metadata.json
	002_tier2_run1/
		samples.csv
		metadata.json
```

This export works for fresh live runs and for saved reports that include embedded Tier 2 posterior payloads.

## References

- Gneiting, T. & Raftery, A. E. (2007). "Strictly Proper Scoring Rules, Prediction, and Estimation." *JASA*, 102(477), 359–378.
