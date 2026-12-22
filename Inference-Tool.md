# Inference Tool

Fit a Gaussian-process emulator to a spectrum and sample the posterior distribution of the free parameters.

---

## Overview

How uncertain is the wind mass-loss rate if the inclination is uncertain too? Leave both free to see which combinations explain the spectrum. Fixing the angle gives an answer conditional on that value.

The Gaussian-process (GP) fit accounts for measurement errors, uncertainty in the emulator's predictions and residuals correlated across neighbouring wavelengths.

## Availability

| Mode | Access |
| --- | --- |
| Local install | Open `/inference` for fitting, sampling and export. |
| HuggingFace Space | Locked in the sidebar. [[Quick Fit]] provides point estimates. |

## Workflow

### From a spectrum to a posterior interval

1. **Find a GP file.** Choose **Specific model** in [[Model Downloader]] and look for `_emu_`. Check that the grid, axes and wavelength range cover your target. A saved GP needs no raw grid.
2. In [[Inference Tool — Stage 1 Setup & Data Loading]], select the grid and file, click **Load Emulator** and choose your observation. Match the flux transform and wavelength range.
3. In [[Inference Tool — Stage 2 Parameter Configuration]], check the priors and any fixed values. If distance is free, tick **I have entered the target distance and uncertainty**.
4. In [[Inference Tool — Stage 3 MLE]], click **Run MLE**. Compare restarts, inspect the lines and check for values at a limit. Stop here for a candidate solution.
5. In [[Inference Tool — Stage 4 MCMC]], click **Run MCMC**. Check the traces before quoting intervals or correlations. Use [[Inference Tool — Export Results]] to save the joint samples, corner plot data or Sirocco inputs.

### Moving from Quick Fit

Start a new fit with a GP emulator. Match the grid axes, viewing angles, flux scale, smoothing and PCA count. Use the same observed pixels and uncertainties. A **Normal** row now contributes a prior density. Quick Fit used its endpoints as search limits.

Compare the line profiles and fitted parameters across the two tools. The GP score includes correlations between wavelengths, so you cannot compare it directly with the Quick Fit χ².

### Check recovery with a known spectrum

In Stage 1 choose **Test Grid (Validation)** and a simulation and angle covered by the emulator. Leave the quantities you want to recover free. Compare the fitted spectrum and the prediction at the known inputs, then locate those inputs in the posterior. Several parameter combinations may fit the same line. The first two tiers of the [[Benchmark Suite]] test reconstruction and recovery across many spectra.

## Controls

**Run MLE** locates one solution. The interface uses the familiar name *maximum likelihood estimation*, but the score also includes the log priors. With informative priors, the search targets a posterior mode in the fitted coordinates.

**Run MCMC** uses Markov chain Monte Carlo to explore the allowed combinations around that solution. You can hold additional parameters at their fitted values. If you do this with inclination, for example, any uncertainty in that angle is lost from the sampled mass-loss rate.

## Outputs

The posterior spectrum uses the individual parameter medians or means. Before quoting an interval, check the fit across the relevant line, the traces and the joint distribution. Report the units, priors and any fixed values. Keep the observation and emulator filenames, excluded pixels, wavelength range, transform and sampling settings with the posterior CSV in `exports/`.

## Troubleshooting

A grid can appear before a trained emulator is available. If the model list is empty, obtain a matching GP `.npz` file. A Quick Fit file belongs in [[Quick Fit]].

## References

[[Quick Start]] · [[Grid Inspector — Available Grids]] · [[Training Tool]] · [[Benchmark Suite — Tier 2 Parameter Recovery]]
