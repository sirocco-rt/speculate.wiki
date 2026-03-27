# Inference Tool — Export Results

Export posterior samples and Sirocco parameter files.

> ← Back to [[Inference Tool]]

---

## Overview

After MCMC completes, two export options are available.  Both write to a configurable output directory (default: `benchmark_results/exports/`).

---

## `.pf` Template Export

Generates a Sirocco `.pf` parameter file populated with the posterior-mean grid parameters.  This file can be used directly as input to a Sirocco simulation that reproduces the inferred best-fit model.

### Contents

- **Grid parameters** — posterior means, with 16th/84th percentile uncertainty bounds attached as comments.
- **Global parameters** — posterior-mean values for Av, log_scale, log_amp, and log_ls.

### Filename

```
speculate_export_YYYYMMDD_HHMMSS.pf
```

The export uses the `Speculate_addons.speculate_benchmark.export_pf_template()` helper, which handles the conversion from emulator space back to physical units (e.g. log₁₀ → linear for `disk.mdot`).

---

## Posterior CSV Export

Writes the full post-burn-in MCMC samples as a CSV file, one row per sample and one column per parameter (using friendly names from Stage 2).

### Contents

- **Columns** — one per sampled parameter (e.g. `disk.mdot`, `KWD.d`, `Av`, `log_scale`, `GP log_amp`, `GP log_ls`)
- **Rows** — every retained MCMC sample (after burn-in and thinning)
- **Metadata** — if an ArviZ summary table is available, summary statistics (mean, std, HDI, ESS, $\hat{R}$) are appended as comment rows

### Filename

```
speculate_posterior_YYYYMMDD_HHMMSS.csv
```

The export uses the `Speculate_addons.speculate_benchmark.export_posterior_csv()` helper.

---

## Using Exported Files

| File | Downstream use |
|------|---------------|
| `.pf` template | Run a Sirocco simulation with the inferred parameters to verify the fit produces the expected spectrum |
| Posterior CSV | Load in Python/R for custom posterior analysis, publication-quality corner plots, or comparison across multiple observations |
