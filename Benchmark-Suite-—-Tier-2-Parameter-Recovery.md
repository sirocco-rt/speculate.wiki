# Benchmark Suite — Tier 2 Parameter Recovery

Measure whether the full inference workflow can recover parameters of held-out synthetic spectra with known truth.

> ← Back to [[Benchmark Suite]]

---

## Overview

Tier 2 is the end-to-end recovery test. For each held-out test-grid
spectrum it loads the spectrum, extracts the ground-truth parameters
from the lookup metadata, runs the full MLE plus `emcee` MCMC pipeline,
and aggregates posterior-mean errors, posterior coverage, posterior
shrinkage, and CRPS into a per-parameter summary. Failed fits and
non-converged MCMC runs are recorded with stage-level diagnostics rather
than suppressed.

Use Tier 2 when a Tier 1 result looks acceptable and you need to
confirm that the rest of the inference workflow — priors, MLE search,
MCMC sampler — actually delivers calibrated posteriors at
training-equivalent resolution.

## Current Metrics

| Metric | Scope | Description |
|--------|-------|-------------|
| **RMSE** | Per parameter | Root-mean-square error of posterior means versus the true values |
| **Bias** | Per parameter | Mean signed offset of posterior means versus truth |
| **CRPS** | Per parameter | Continuous Ranked Probability Score computed from posterior samples |
| **Shrinkage** | Per parameter | Relative posterior narrowing compared with the Uniform prior width |
| **Coverage @ 68%, 95%, 99.7%** | Per parameter | Empirical credible-interval coverage |
| **Coverage curve** | Per parameter | PP-style coverage values across many nominal credibility levels |

The tier summary also tracks how many spectra were processed, how many failed, and how many MCMC runs did not converge.

## Parameter Transform Notes

Ground-truth comparison happens in physical Sirocco units where needed.

- `param1` is converted from `log10(disk.mdot)` back to an absolute disk mass-loss rate.
- `param2` is stored as a wind-to-disk ratio and is converted to an absolute wind mass-loss rate after `disk.mdot` is known.
- `param3` and `param5` are converted back from log-space.
- Other active parameters are compared in their direct stored units.

## Outputs

Tier 2 reports currently carry:

- per-spectrum fit summaries
- aggregate metric tables by parameter
- failure counts and a `failure_log` with the failed stage, error message, and traceback
- convergence counts
- serialised posterior payloads when the report is saved with them included, including samples, labels, summaries, full chains, and best-fit spectrum data when available

## References

- Gneiting, T. & Raftery, A. E. (2007). "Strictly Proper Scoring Rules, Prediction, and Estimation." *JASA*, 102(477), 359–378.
