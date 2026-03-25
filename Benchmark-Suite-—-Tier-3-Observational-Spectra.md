# Benchmark Suite — Tier 3 Observational Spectra

Tier 3 measures **real-world utility**: can the emulator fit actual observations and produce physically plausible inputs for the radiative transfer code?

---

## Overview

Tier 3 applies the trained emulator to observed UV spectra and evaluates how well the inferred model reproduces the data.  Unlike Tier 2 (which uses synthetic spectra with known ground truth), Tier 3 has no "correct answer" — goodness-of-fit and physical plausibility are the primary criteria.

---

## Planned Metrics

_TODO: Document Tier 3 metrics as they are developed._

| Metric | Scope | Description |
|--------|-------|-------------|
| **Reduced χ²** | Per-observation | Goodness-of-fit at the MAP/posterior-mean solution |
| **Posterior Predictive Coverage** | Per-observation | Fraction of observed flux points within the 95% posterior predictive envelope |
| **Sirocco verification RMSE** | Per-observation | Spectral RMSE between emulator prediction and full Sirocco simulation at inferred parameters |

---

## Export for Verification

The inference tool's "Export .pf Template" feature writes a Sirocco parameter file at the posterior-mean values, allowing users to run a full radiative transfer simulation and compare against the emulator prediction.
