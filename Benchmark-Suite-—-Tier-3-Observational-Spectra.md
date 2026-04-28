# Benchmark Suite — Tier 3 Observational Spectra

Measure observational goodness-of-fit and posterior-predictive coverage when no synthetic ground truth is available.

> ← Back to [[Benchmark Suite]]

---

## Overview

Tier 3 is the realistic-data check. It reads an observation from CSV,
trims it to the benchmark wavelength range, builds a continuum-based
uncertainty when the file lacks an `error` column, and runs the same
MLE-plus-MCMC pipeline used by the [[Inference Tool]]. The reported
outputs focus on goodness of fit (reduced χ²) and posterior-predictive
calibration (the fraction of observed pixels falling inside the
2.5–97.5 percentile predictive envelope).

Tier 3 is **not** a truth-recovery benchmark; the truth is unknown.
When a grid identifier is available, the tier additionally exports a
Sirocco `.pf` template at the posterior mean so the inferred parameters
can be verified outside the emulator with a full Sirocco run.

## Current Outputs

| Output | Scope | Description |
|--------|-------|-------------|
| **Reduced χ²** | Per observation | Fit quality at the MLE solution |
| **PPC coverage** | Per observation | Fraction of observed pixels that fall inside the 2.5 to 97.5 percentile posterior-predictive envelope |
| **MCMC summary** | Per observation | Posterior summary statistics returned by the Tier 3 MCMC pass |
| **MCMC convergence flag** | Per observation | Whether the Tier 3 MCMC helper reported convergence |
| **Optional `.pf` path** | Per observation | Exported Sirocco input file when a grid name is available and export succeeds |

## What Tier 3 Is Not

- It is **not** a truth-recovery benchmark like Tier 2.
- It does **not** currently compute a built-in Sirocco verification RMSE in the backend.

## Behind The Scenes

The posterior predictive check draws a subset of posterior samples, evaluates the model flux for each one, and measures what fraction of the observed flux points lie inside the resulting 95% predictive envelope.

## Export For Verification

If a grid identifier is available, Tier 3 attempts to export a Sirocco `.pf` file from the posterior-mean parameters so you can run a full radiative-transfer verification outside the emulator. Export failures are logged and do not stop the benchmark; `pf_path` appears in the report only when the export succeeds.
