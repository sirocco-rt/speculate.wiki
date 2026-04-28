# Inference Tool

Fit a trained Gaussian-process emulator to an observed or validation spectrum, then refine the solution with maximum likelihood and `emcee` MCMC.

---

## Overview

The Inference Tool is Speculate's full posterior workflow. Starting from a
Gaussian-process emulator trained by the [[Training Tool]], it loads an
observation (or a held-out synthetic spectrum), configures priors on both
grid and nuisance parameters, runs a multi-restart MLE search to locate
the likelihood peak, then samples the posterior with an `emcee` ensemble
using a `DEMove` plus `DESnookerMove` proposal mix. The notebook closes
with burn-in / thinning diagnostics, corner plots, and exports for both
posterior samples and a Sirocco `.pf` template.

The four stages run in sequence — each one's output drives the next —
but the stage pages can be opened independently for reference. The
notebook keeps the wavelength window, flux transform, and prior choices
consistent across stages.

## Availability

| Mode | Available |
|------|-----------|
| Local install | Yes |
| HuggingFace Space | No (locked) |

The hosted Space exposes only the [[Quick Fit]] alternative.

## When To Use The Inference Tool

Use this tool, rather than [[Quick Fit]], when you need:

- a Gaussian-process emulator instead of a neural-network or grid
  interpolant surrogate;
- a full posterior with quantified uncertainties, not a point estimate;
- validation runs against held-out synthetic spectra with known truth;
- exports — `.pf` templates or posterior CSVs — for downstream Sirocco
  re-runs or external posterior analysis.

## Stages

1. **[[Inference Tool — Stage 1 Setup & Data Loading]]** — choose a grid
   dataset, load an emulator, and select either an uploaded observation
   or a paired validation spectrum.
2. **[[Inference Tool — Stage 2 Parameter Configuration]]** — fix or
   free each parameter and set priors for both grid axes and nuisance
   terms.
3. **[[Inference Tool — Stage 3 MLE]]** — run a multi-restart MLE search
   (CMA-ES by default) to find the best-fit starting point.
4. **[[Inference Tool — Stage 4 MCMC]]** — sample the posterior with
   `emcee` and review the burn-in, thinning, and corner diagnostics.
5. **[[Inference Tool — Export Results]]** — write the retained samples
   and a Sirocco template to `exports/`.

## References

- `speculate_inference.py` — full marimo notebook driving the tool.
- [[Training Tool]] — produces the emulator that this tool consumes.
- [[Quick Fit]] — lightweight alternative for fast point estimates.
