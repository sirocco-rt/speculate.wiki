# Benchmark Suite — Tier 2 Parameter Recovery

Tier 2 measures **predictive power**: can the emulator recover the physical parameters of unseen simulations?

---

## Overview

Tier 2 uses a held-out test grid (spectra not used during training) to evaluate the full inference pipeline: emulator prediction → MLE → MCMC posterior sampling → comparison with known ground truth.

---

## Current Metrics

| Metric | Scope | Description |
|--------|-------|-------------|
| **RMSE of posterior means** | Per-parameter | Accuracy of point estimates |
| **Bias** | Per-parameter | Systematic over/underestimate |
| **CRPS** | Per-parameter | Continuous Ranked Probability Score — proper scoring rule combining sharpness and calibration |
| **Shrinkage** | Per-parameter | $1 - \sigma_{\text{post}} / \sigma_{\text{prior}}$; information gain from the data |
| **Coverage @ 68%, 95%** | Per-parameter | Fraction of test cases where truth falls within credible interval |
| **PP-plot** | Per-parameter | Coverage probability curve — well-calibrated models lie on the diagonal |

---

## Planned Enhancements

_TODO: Document additional Tier 2 metrics as they are developed._

- Joint (multi-parameter) coverage assessment
- Posterior predictive spectral residual at recovered parameters
- Improved convergence diagnostics and failure classification

---

## References

- Gneiting, T. & Raftery, A. E. (2007). "Strictly Proper Scoring Rules, Prediction, and Estimation." *JASA*, 102(477), 359–378.
