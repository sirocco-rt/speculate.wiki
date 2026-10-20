# Inference Tool — Export Results

Write the retained MCMC samples and a Sirocco `.pf` template to disk, or run
the selected posterior mean or median model directly through Sirocco.

> ← Back to [[Inference Tool]]

---

## Overview

The export stage activates once Stage 4 has produced a usable posterior.
It writes artefacts into a chosen output directory (default `exports/`):
a Sirocco parameter-file template built from the selected mean or median grid
parameters together with 16th/84th-percentile bounds, a posterior CSV
containing the retained post-burn, post-thin samples with optional ArviZ
summary metadata appended through the export helper, and a cornerplot data
bundle containing the samples and plotting metadata needed to recreate the
MCMC corner plot outside Speculate. Filenames and bundle directories carry
timestamps so multiple runs do not collide.

These files are not used by Speculate itself — they are intended for
downstream Sirocco re-runs of the inferred parameters and for
external posterior analysis (e.g. publication-quality corner plots,
cross-observation comparisons).

## Controls

| Control | What it does |
|---------|---------------|
| **Output directory** | Sets the destination folder; defaults to `exports` |
| **Export .pf Template** | Writes the parameter vector selected in Stage 4 |
| **Sirocco CPUs** | Selects the number of local Sirocco processes; defaults to half of the detected logical CPUs |
| **Run Sirocco Model** | Writes and runs the selected summary `.pf`, then overlays the generated spectrum on the MCMC best-fit plot |
| **Export Posterior CSV** | Writes the retained post-burn, post-thin MCMC samples |
| **Export Cornerplot Data** | Writes a re-plot-ready cornerplot data bundle for the current MCMC posterior |

## `.pf` Template Export

The `.pf` export uses the same selected parameter vector as the spectrum plot, including any parameters frozen during MCMC. Nuisance parameters are included as annotations; the corresponding transformations are applied to the simulated spectrum.

Current behaviour:

- grid parameters are matched by their internal labels, independently of sampled-column order
- 16th and 84th percentile bounds are attached for each grid parameter
- nuisance values come from the same selected parameter vector
- the header records `mean` or `median` and the displayed-coordinate summary convention
- the interval is labelled as the equal-tailed 16th–84th percentile interval
- the selected Stage 1 grid name is carried into the export helper
- Fixed local covariance kernels are not exported to `.pf`; they are likelihood-side nuisance terms used to weight the fit, not physical Sirocco input parameters

Filename pattern:

```
speculate_export_YYYYMMDD_HHMMSS.pf
```

The notebook uses `Speculate_addons.speculate_benchmark.export_pf_template(...)` for the final file write.

## Direct Sirocco Model Run

**Run Sirocco Model** sits beside **Export .pf Template**. The button is green
when the Tier 3 runtime probe finds `sirocco` and `Setup_Sirocco_Dir`, including
a discoverable sibling `sirocco/` installation. It is red and disabled when
the runtime is unavailable, with the missing command names shown below the
controls.

The adjacent **Sirocco CPUs** slider defaults to half of the detected logical
CPUs and ranges up to the host CPU count. Multi-CPU runs additionally require
`mpirun`, which is included in the availability check. The run uses the current
selected MCMC summary grid parameters, including any grid parameters frozen
during MCMC. Speculate resolves the fitted or fixed inclination and writes a
single-observer `.pf`, runs the shared Tier 3 Sirocco subprocess path, and
reduces the native `.spec` diagnostics so the fitted-inclination observer
column is selected. The generated spectrum is transformed in the fitted
model's flux space, including emulator smoothing when applicable, followed by
the fitted extinction, Chebyshev terms, and distance scale. The result appears
as a solid purple **Sirocco Model** line on the matching MCMC spectrum
plot. A new MCMC run clears the previous comparison. Changing the summary
hides an overlay generated from a different parameter vector; it never launches
a simulation. Exports and Sirocco runs require an explicit button click.

Each direct simulation receives a unique
`speculate_sirocco_<timestamp>_<unique>/` subdirectory inside the selected
output directory. The generated `.pf`, native and reduced `.spec`, setup log,
run log, signal log, and other Sirocco sidecars remain there. Ordinary `.pf`,
posterior CSV, and cornerplot exports continue to use the selected output
directory itself.

The Sirocco slider, button, runtime probe, and execution path are not created
when `SPACE_ID` indicates the Hugging Face Space environment. The ordinary
`.pf`, posterior CSV, and cornerplot exports are unaffected.

## Posterior CSV Export

The CSV export writes the retained MCMC samples with the current MCMC label list.

Current behaviour:

- one column per sampled parameter label
- one row per retained sample, in displayed coordinates (including distance in pc)
- the header records the selected statistic and coordinate convention
- if an ArviZ summary table is available, its finite values are appended as metadata through the export helper

Filename pattern:

```
speculate_posterior_YYYYMMDD_HHMMSS.csv
```

The notebook uses `Speculate_addons.speculate_benchmark.export_posterior_csv(...)` for the write step.

## Cornerplot Data Export

The cornerplot export writes the same retained MCMC samples used by the displayed corner plot, plus metadata that records how the plot was configured.

Current behaviour:

- one bundle is written for the current inference MCMC result
- `samples.csv` stores the retained samples in displayed coordinates using stable `param_000`, `param_001`, ... columns
- `metadata.json` maps those columns back to the displayed parameter labels
- metadata records `summary_statistic`, `summary_space`, `summary_version`, and the selected corner point marker
- metadata includes truth values when available, prior ranges when the full-prior corner view exists, corner quantiles, contour levels, title format, burn-in, thinning, walker/step counts, and summary statistics
- `manifest.json` lists the exported dataset and file paths inside the bundle

Bundle pattern:

```text
speculate_cornerplot_YYYYMMDD_HHMMSS/
	manifest.json
	001_inference_YYYYMMDD_HHMMSS/
		samples.csv
		metadata.json
```

The notebook uses `Speculate_addons.speculate_benchmark.export_cornerplot_data(...)` for the write step.

## Using Exported Files

| File | Downstream use |
|------|---------------|
| `.pf` template | Run a Sirocco simulation with the inferred parameters to verify the fit produces the expected spectrum |
| Direct Sirocco result | Inspect the native radiative-transfer spectrum against the selected summary emulator in the notebook |
| Posterior CSV | Load in Python/R for custom posterior analysis, publication-quality corner plots, or comparison across multiple observations |
| Cornerplot data bundle | Recreate the displayed MCMC corner plot in another plotting system, including Altair-based re-plotting tools |

## Troubleshooting

- **The export controls are missing**: Stage 4 has not yet produced samples and a fitted model.
- **The file is written somewhere unexpected**: check the current Output directory field before exporting.
- **The `.pf` export fails**: the benchmark export helper or the selected grid metadata may be unavailable.
- **Run Sirocco Model is red**: install Sirocco alongside Speculate, or place `sirocco` and `Setup_Sirocco_Dir` on `PATH`.
- **The button turns red above one CPU**: install `mpirun`, or select one CPU.
- **The Sirocco controls are absent**: direct Sirocco execution is intentionally unavailable in Hugging Face Space mode.
- **An older Sirocco line disappeared**: the comparison must match the current summary and MCMC run. Switch back to its summary or explicitly run a new comparison.
- **The cornerplot bundle is missing truth lines**: truth values are only available when the inference run was tied to a test-grid spectrum with lookup metadata.
