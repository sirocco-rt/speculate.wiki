# Benchmark Suite

Check GP reconstructions, test recovery of known parameters and compare fits to observations.

---

## Overview

An emulator with a small average error can still displace the absorption edge you use to estimate a wind speed. **Tier 1** checks that feature. **Tier 2** tests whether fitting simulated spectra recovers the input parameters. **Tier 3** compares an observation with the fitted emulator and a new Sirocco calculation.

## Availability

| Mode | Access |
| --- | --- |
| Local install | Open `/benchmark` to view, compare and run reports. Tier 3 needs Sirocco. |
| HuggingFace Space | Locked in the sidebar. |

## Workflow

1. For a saved run, use **Select a report** and **Load**, or **Upload JSON report**. The file list matches `benchmark_results/benchmark_report*.json`.
2. For a new run, choose **Emulator** from `Grid-Emulator_Files/`. Check the matched grid and test grid. **Tiers to run** starts with Tier 1 selected.
3. Choose the settings for your question. Clear **Tier 1** if you only want Tier 2 or 3. Selecting Tier 3 triggers the Sirocco check before any tier runs.

| Your aim | What to select | What to check |
| --- | --- | --- |
| Check that the fits run | [[Benchmark Suite — Tier 2 Parameter Recovery]] with the paired test grid and the default five files | Confirm the intended runs and angles finish. With five scored fits, one case changes coverage by 20 percentage points. |
| Test a line profile | [[Benchmark Suite — Tier 1 Grid Reconstruction]] with the matching processed grid. Add the paired test grid for an independent check. | Compare the PCA-only and GP errors at the line while the live curves are open. |
| Estimate parameter coverage | Tier 2 with the parameter free. Increase **Max test spectra (Tier 2)** up to 50 if enough files are available. | Check the number of scored cases, the interval level and the flagged chains. |
| Check a fit to real data | [[Benchmark Suite — Tier 3 Observational Spectra]] with the observation, its priors and a local Sirocco installation | Match the pixels to the original fit. Tier 3 starts with the full emulator band. |

Before clicking **Run Benchmark**, check for an interrupted [[Tier 2|Benchmark-Suite-—-Tier-2-Parameter-Recovery]] run. Move its checkpoint aside if the settings or model have changed. For a Quick Fit model, use its own **Test Grid** diagnostics.

### Compare two PCA counts

Keep the training grid, axes, band, scale, smoothing and kernel fixed. Run Tier 1 for each model and keep both reports. If you want to know whether the extra components improve a mass-loss estimate, run Tier 2 on the same files and angles with the same free parameters, sampling settings and statistic. Compare bias and coverage as well as the average error.

## Controls

- **Select reports to compare** and **Load Comparison** show Tier 1 summary measures and Tier 2 parameter RMSE for at least two reports. Open Tier 3 reports individually.
- **Report posterior medians** starts selected for a new report. Switch to means to change the summary of existing draws. A loaded report uses its saved choice. Older reports without a choice start on means.
- **Save report with selected summary** writes a separate `benchmark_results/benchmark_report_<mean-or-median>_<time>.json`.

## Outputs

A live run saves `benchmark_results/benchmark_report_live_YYYYMMDD_HHMMSS.json`.

| Tier | In the report | What else to keep |
| --- | --- | --- |
| 1 | Summary and component statistics | Keep the emulator and matching grid to reproduce the live reconstruction explorer. |
| 2 | Recovery results and, where present, posterior draws and chains | Record **Flux Transform** separately. The shared settings include paths, angles and sampling details but omit this selection. |
| 3 | Results for each target and paths to the detailed files | Keep the files in `exports/` at those paths for the spectral and posterior plots. |

### What does coverage count?

In **Tier 2**, choose a parameter and count the test cases whose interval contains its known value. In **Tier 3**, **PPC coverage** counts observed pixels inside a predicted flux envelope for one spectrum. A high fraction of pixels inside that envelope tells you little about whether the wind parameters have been recovered.

## Troubleshooting

If a required grid is missing, check the filenames shown below **Emulator**. A downloaded emulator alone may lack the corresponding processed grid. For Tier 3, check the Sirocco commands before starting a combined run.

## References

[[Training Tool]] · [[Inference Tool]] · [[Grid Inspector — Available Grids]] · [[Quick Fit — Stage 4 Results & Export]]
