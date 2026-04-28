# Inference Tool — Export Results

Write the retained MCMC samples and a Sirocco `.pf` template to disk for later reuse.

> ← Back to [[Inference Tool]]

---

## Overview

The export stage activates once Stage 4 has produced a usable posterior.
It writes two artefacts into a chosen output directory (default
`exports/`): a Sirocco parameter-file template built from the posterior
mean grid parameters together with 16th/84th-percentile bounds, and a
posterior CSV containing the retained post-burn, post-thin samples with
optional ArviZ summary metadata appended through the export helper.
Filenames carry an ISO timestamp so multiple runs do not collide.

These files are not used by Speculate itself — they are intended for
downstream Sirocco re-runs of the inferred parameters and for
external posterior analysis (e.g. publication-quality corner plots,
cross-observation comparisons).

## Controls

| Control | What it does |
|---------|---------------|
| **Output directory** | Sets the destination folder; defaults to `exports` |
| **Export .pf Template** | Writes a Sirocco parameter-file template from posterior means |
| **Export Posterior CSV** | Writes the retained post-burn, post-thin MCMC samples |

## `.pf` Template Export

The `.pf` export is built from the posterior-mean **grid parameters** plus the posterior-mean **nuisance parameters**.

Current behaviour:

- the first `n_grid` sampled dimensions are averaged to form the template centre
- 16th and 84th percentile bounds are attached for each grid parameter
- posterior-mean nuisance parameters are passed through alongside the grid values
- the selected Stage 1 grid name is carried into the export helper

Filename pattern:

```
speculate_export_YYYYMMDD_HHMMSS.pf
```

The notebook uses `Speculate_addons.speculate_benchmark.export_pf_template(...)` for the final file write.

## Posterior CSV Export

The CSV export writes the retained MCMC samples with the current MCMC label list.

Current behaviour:

- one column per sampled parameter label
- one row per retained sample
- if an ArviZ summary table is available, its finite values are appended as metadata through the export helper

Filename pattern:

```
speculate_posterior_YYYYMMDD_HHMMSS.csv
```

The notebook uses `Speculate_addons.speculate_benchmark.export_posterior_csv(...)` for the write step.

## Using Exported Files

| File | Downstream use |
|------|---------------|
| `.pf` template | Run a Sirocco simulation with the inferred parameters to verify the fit produces the expected spectrum |
| Posterior CSV | Load in Python/R for custom posterior analysis, publication-quality corner plots, or comparison across multiple observations |

## Troubleshooting

- **The export controls are missing**: Stage 4 has not yet produced samples and a fitted model.
- **The file is written somewhere unexpected**: check the current Output directory field before exporting.
- **The `.pf` export fails**: the benchmark export helper or the selected grid metadata may be unavailable.
