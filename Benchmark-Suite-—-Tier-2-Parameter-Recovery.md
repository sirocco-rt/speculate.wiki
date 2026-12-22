# Benchmark Suite — Tier 2 Parameter Recovery

Test whether the fitted parameters and their credible intervals recover known Sirocco inputs.

> ← Back to [[Benchmark Suite]]

---

## Overview

Tier 2 fits simulated spectra with known inputs. It tests how often the posterior intervals contain those inputs. **Coverage applies to the setup you test.** At the defaults, distance, extinction and tilt are fixed. A fit to an observation with those quantities free has additional sources of uncertainty.

For a CV, `wind.mdot` is the wind-to-disc ratio. To check a mass-loss rate in solar masses per year, you also need the disc rate.

## Availability

| Mode | Access |
| --- | --- |
| Local install | Requires a GP emulator and the paired local test grid. |
| HuggingFace Space | The Benchmark Suite is locked. |

## Workflow

1. Choose **Emulator**, select **Tier 2** and check the matched test directory. Extract `run*.spec` files there. A missing `grid_run_lookup_table.parquet` is requested from HuggingFace.
2. Set **Flux Transform** to match the emulator. It starts on **linear** and also offers **log** and **continuum-normalised**. The fit excludes 10 Å at either end of the emulator range. Synthetic errors start at 2% of the fitted continuum.
3. Choose **Inclinations (Tier 2)** and **Max test spectra (Tier 2)**. Files are sorted by filename before taking the requested number. The chosen angles cycle through the files in order.
4. Check the freeze controls and any previous run before clicking **Run Benchmark**. Review failed fits and flagged chains before interpreting the scores.

> **Starting a fresh comparison?** Move `benchmark_results/benchmark_partial_<emulator>.jsonl` aside first. The viewer can reuse completed cases with the same emulator filename, run number and angle even after you change settings or retrain under the same name. Leave the file in place to resume an interrupted run.

## Controls

| Control | Default and range |
| --- | --- |
| **Max test spectra (Tier 2)** | 5, from 1 to 50 |
| **Inclinations (Tier 2)** | 55° if offered, otherwise the first supported angle. Variable angles are limited to the trained range. A fixed-angle filename selects that angle. |
| **MLE restarts (Tier 2/3)** | 5, from 1 to 10. Each Tier 2 start has a budget of 10,000 evaluations. |
| **MCMC steps (Tier 2/3)** | 5,000 per walker, from 100 to 10,000 in steps of 100. The viewer uses 64 walkers. |

**Stage 2 — MLE** freezes parameters at their initial values. **Stage 4 — MCMC** freezes them at the fitted values. Both start with extinction and tilt fixed at zero and distance fixed at 100 pc. Distance stays fixed even if its box is cleared. Grid and global GP parameters start free. Fixed local covariance kernels are disabled.

### Plan the test cases

**CV boundary-layer axes 7 and 8.** Speculate 0.6.0 compares fitted fractions with luminosity in erg s⁻¹ and temperature in K. This affects all 50 runs in the CV boundary-layer test grid. Disregard bias, RMSE, CRPS, coverage and any other comparison with the reference values for [[these two axes|Grid-Inspector-—-Available-Grids]]. You can still assess the other parameters.

Select five files and angles 30°, 55° and 80° in that order. The five fits use 30°, 55°, 80°, 30° and 55°. To compare the **same runs** at two angles, run the tier twice with one angle selected each time and keep the file set unchanged. To measure recovery of a particular axis, keep it free for MCMC and confirm that the lookup table supplies its true value. An axis frozen for sampling has no posterior interval to score.

Use the default number of cases for a small check of the workflow. If all five cases contribute to a parameter, one case changes its coverage by 20 percentage points. Increase **Max test spectra (Tier 2)** when you need finer resolution and the paired grid has enough files.

### Burn-in and sampling checks

**Tier 2 caps burn-in at 500 steps.** If the longest autocorrelation time exceeds 250 steps, this removes less than twice that time. Inspect the retained traces for drift. Tier 3 uses 500 as a floor.

For valid autocorrelation times, burn-in is $\min(500,\lceil2\tau_{\max}\rceil)$ steps. The thinning interval is $\max(1,\lfloor0.3\tau_{\min}\rfloor)$, capped by the remaining steps. If the times are unavailable, burn-in is 500 and thinning is 1. A discard count that would exhaust the chain is reduced to half its length, rounded down.

A chain is flagged if any autocorrelation time is unavailable or invalid, the run spans fewer than 50 autocorrelation times for any parameter, or any effective sample size is below 100. The estimate uses walkers times post-burn steps **before thinning**, divided by that parameter's autocorrelation time.

## Outputs

| Measure | What to check |
| --- | --- |
| RMSE and bias | Root mean square and mean signed differences between the selected posterior centres and the known inputs |
| Continuous ranked probability score (CRPS) | Agreement of the full marginal posterior with the true value. Smaller is better. |
| Shrinkage | $1-\overline{\sigma}_{\rm post}/(W/\sqrt{12})$, with $W$ the emulator range for the parameter |
| Coverage | Counts and fractions containing truth in equal-tailed 68%, 95% and 99.7% intervals, with 95% Wilson intervals. Compare all scored runs with the subset passing the diagnostics. |

### Interpret a recovery result

1. Check the processed, failed and flagged counts. In **Aggregate Metrics**, read the numerator and denominator for each parameter. A failed fit and a completed fit with a flagged chain affect the sample differently.
2. Open **PP-Plot (Calibration)** and start with **All Runs**. Below the diagonal, intervals contain the truth less often than their nominal level. Above it, they contain it more often. Compare **Converged Runs** to see whether excluding flagged cases changes the conclusion.
3. Compare bias and RMSE for the same physical coordinate across runs. Large RMSE with small bias can arise when positive and negative errors cancel in the mean. Strong shrinkage alone only tells you the posterior narrowed. Check coverage to see how often those intervals contain the truth.

### How much does a coverage percentage tell you?

Consider the **All Cov@68%** column. For each spectrum with a known input and a sampled parameter, the tool takes the 16th and 84th percentiles and checks whether the input lies between them. The fraction of successful checks is the measured coverage.

Read the coverage alongside the number of contributing cases and the **95% Wilson interval**. A small sample can give a wide interval even when the measured percentage looks close to the target. The Wilson interval describes uncertainty in the coverage fraction. The 68% posterior interval describes a parameter of one wind.

### Inspect a particular spectrum

Use **Test spectrum index** to compare **MLE Objective Optimum** with the model at posterior medians or means. Switching centre changes RMSE and bias. Coverage and CRPS use the same draws. The corner plots offer automatic and prior ranges where available. Marginalised views hide the tilt and GP covariance terms.

**Export Cornerplot Data** writes the available cases to `exports/benchmark_tier2_cornerplots_<timestamp>/`, with a manifest, sample tables and plotting metadata.

## Troubleshooting

Missing truth values prevent scoring that parameter. Check the lookup row and run number. Inspect **Failure Log** for loading, fitting and sampling errors.

## References

[[Grid Inspector — Available Grids]] · [[Inference Tool — Stage 3 MLE]] · [[Benchmark Suite — Tier 3 Observational Spectra]]
