# Inference Tool — Export Results

Save the retained posterior, recreate the corner plot or compare the fitted model with a Sirocco simulation.

> ← Back to [[Inference Tool]]

---

## Overview

There are two quite different reasons to save a fit. If you want Sirocco to calculate a spectrum, you need a single set of physical parameters. If you want to know the uncertainty on the wind mass-loss rate, you need the combinations of parameters that occurred together during sampling. Save both products if you plan to do both calculations.

Complete [[Inference Tool — Stage 4 MCMC]] first. Check whether the plot uses medians or means. The parameter file and direct simulation use that choice, including any fixed parameters. The sample files retain the individual draws.

## Availability

| Mode | Access |
| --- | --- |
| Local install | Choose an output directory and export or simulate. A Sirocco installation is needed for the simulation. |
| HuggingFace Space | The Inference Tool is locked. Direct Sirocco controls are also hidden when `SPACE_ID` is set. |

## Workflow

1. Check the posterior traces, summary and spectrum.
2. Set **Output directory**. The default is `exports/`. An empty entry also uses this directory.
3. Click each export you need. Check the reported path. To compare the emulator with a simulation, select **Sirocco CPUs** and click **Run Sirocco Model**.

## Controls

| I need to… | Action | Output under the chosen directory |
| --- | --- | --- |
| Run one parameter vector elsewhere | **Export .pf Template** | `speculate_export_<timestamp>.pf` |
| Calculate a derived quantity with its uncertainty | **Export Posterior CSV** | `speculate_posterior_<timestamp>.csv` |
| Recreate the corner plot and its labels | **Export Cornerplot Data** | `speculate_cornerplot_<timestamp>/` |
| Compare the fitted emulator with a direct simulation | **Run Sirocco Model** | `speculate_sirocco_<timestamp>_<unique>/` and a purple spectrum on the matching plot |

The timestamp is `YYYYMMDD_HHMMSS`. Repeating a manual CSV or parameter export in the same second can replace the earlier file. Corner plot directories gain a numeric suffix if needed.

## Outputs

- The **parameter file** uses the grid template and one observer. Inclination comes from the fitted axis, the fixed angle in the filename or the grid default. The header records the selected statistic, any defaulted physical axes, nuisance values and available 16th–84th percentile intervals for sampled grid parameters. Fixed local covariance kernels are excluded.
- The **posterior CSV** starts with `#` comments, including available summary statistics. Each row is a retained draw. Each sampled parameter has a column. Distance is in pc and logarithmic grid axes retain their displayed coordinates.
- The **corner plot directory** contains `manifest.json` and a numbered subdirectory with `samples.csv` and `metadata.json`. The metadata maps `param_000`, `param_001` and subsequent columns to the labels. It also records plot settings, prior ranges, sampling details and any validation truth.
- A **direct simulation** keeps the parameter file, native spectrum, `reduced_spec/`, `setup_sirocco_dir.log` and `sirocco_run.log`. The comparison applies the fitted preprocessing, extinction, tilt and flux scale. Changing the summary hides a mismatched overlay. Run again for the new summary.

### Derive the CV wind mass-loss rate

Use the posterior CSV and skip the initial `#` comment lines. Check the coordinates in [[Grid Inspector — Available Grids]] even when the CSV header omits the logarithm. For a CV, the disc column $x$ holds $\log_{10}$ of the accretion rate in solar masses per year. The wind column $r$ holds the linear wind-to-disc ratio.

Calculate $\dot M_{\rm wind}=r\,10^x$ in solar masses per year **for each row**. Then take the median and the 16th and 84th percentiles of those rates. Keeping the two values from the same draw preserves their correlation. If a parameter was fixed, use that constant in every row.

For an AGN, the wind ratio itself is logarithmic and the disc rate is scaled to the Eddington rate. The CV calculation does not apply. A `.pf` converts the selected point to physical inputs, while interval comments refer to sampled coordinates.

### Check the Sirocco parameter file

In the CV `.pf`, `Disk.mdot(msol/yr)` and `Wind.mdot(msol/yr)` both give physical rates in solar masses per year. Check `Spectrum.angle(0=pole)` against the intended observer. Interval annotations refer to the sampled coordinates, so use the posterior CSV to calculate uncertainties on derived quantities.

### Why does the purple curve differ from the native spectrum?

Sirocco writes an observer spectrum at 100 pc. Speculate keeps that calculation and a reduced file with the observer column separated from the diagnostic totals. For the overlay it then applies the fitted preprocessing, extinction, continuum tilt and distance correction. To reproduce the purple curve outside the notebook, start from the observer column and apply the same corrections. Reading the column labelled `Created` would give you a different spectrum.

## Troubleshooting

**Sirocco CPUs** ranges from one to the detected CPU count. It starts at half that count rounded down, with a minimum of one. If the run button is disabled, check for `sirocco` and `Setup_Sirocco_Dir`. More than one CPU also requires `mpirun`. If the selected posterior model is unavailable, inspect the Stage 4 result before exporting a template.

## References

[[Inference Tool — Stage 4 MCMC]] · [[Benchmark Suite — Tier 3 Observational Spectra]] · [Sirocco parameter files](https://sirocco-rt.readthedocs.io/en/latest/input/overview.html) · [Sirocco spectrum columns](https://sirocco-rt.readthedocs.io/en/latest/output/spectrum_files.html)
