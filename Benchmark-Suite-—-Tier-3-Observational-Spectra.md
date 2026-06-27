# Benchmark Suite — Tier 3 Observational Spectra

Measure observational goodness-of-fit and posterior-predictive coverage when no synthetic ground truth is available.

> ← Back to [[Benchmark Suite]]

---

## Overview

Tier 3 is the realistic-data check. It reads each observation from CSV,
trims it to the **Tier 3 Fitting Wavelength Range (Å)** selected in the runner,
builds a continuum-based
uncertainty when the file lacks an `error` column, and runs the same
MLE-plus-MCMC pipeline used by the [[Inference Tool]]. The MLE stage uses
five restarts by default before the MCMC pass explores the posterior with
64 walkers, 2500 steps, and a 500-step burn-in floor. The Benchmark Viewer
shares the **MLE restarts (Tier 2/3)** and **MCMC steps (Tier 2/3)** controls
between Tier 2 and Tier 3; Tier 3 keeps the inference-style 64-walker and
500-burn-in defaults fixed.

Because Tier 3 fits real observations, every nuisance parameter carries physical
information. Following the migration to including nuisance parameters in
inference, the Tier 3 MCMC samples **all** nuisance parameters — extinction
(`Av`), distance (`log_scale`, under its distance prior), continuum tilt
(`cheb:1`), and the GP covariance terms — rather than freezing them at their MLE
values. Expect Tier 3 MCMC runs to explore a higher-dimensional posterior than
before this change.
The runner's **Tier 3 Fitting Wavelength Range (Å)** slider defaults to the
selected emulator's full wavelength coverage, so by default Tier 3 fits over
everything the emulator was trained on. Narrowing the slider restricts the
whole pipeline — the observation, the MLE/MCMC fit, and the verification
Sirocco simulation are all evaluated only over the chosen sub-range. The slider
bounds are read from the emulator's stored wavelength grid, and the requested
window is clamped to that coverage: Tier 3 fails early rather than
extrapolating emulator spectra beyond the trained wavelength grid.

When **Tier 3** is selected in **Tiers to run** and one or more
**Observations (Tier 3)** are selected, the runner shows a **Tier 3 Distance
Priors** configurator. Each selected observation has its own **Mean (pc)**,
**Min (pc)**, and **Max (pc)** controls. The mean sets the MLE starting
distance and the min/max fields define the allowed distance-prior range for
that observation. Recognised local observation files for Ix Vel, RW Sex,
RW Tri, UX UMa, and V3885 Sgr prefill published working distances and 1-sigma
ranges; other observations default to 100 pc with a 90 to 110 pc range.
Speculate converts these parsec values to the backend `log_scale` parameter
before running MLE, so the saved report records both the user-facing pc prior
and the internal log-scale range used for the fit.

Tier 3 is **not** a truth-recovery benchmark; the truth is unknown.
Instead, it now performs a strict full-Sirocco verification step: the
posterior-mean parameters are exported to a Sirocco `.pf`, Sirocco is run,
the generated `.spec` is reduced to the columns Speculate uses, and the
resulting Sirocco spectrum is compared with the observation and emulator
posterior-mean model.

Before Tier 3 runs, the Benchmark Viewer checks for the required Sirocco
commands. Tier 3 fails immediately if `sirocco`, `Setup_Sirocco_Dir`, or
`mpirun` (when more than one CPU is selected) is unavailable, or if the
Sirocco subprocess exits with an error.

If a remote session has forgotten the Sirocco path setup, Speculate first
tries to repair the process environment by using `SIROCCO`, a sibling
`sirocco/` checkout next to the `speculate/` repository, or `~/sirocco`.
When found, it adds `bin/` to `PATH` and `py_progs/` to both `PATH` and
`PYTHONPATH` before reporting missing commands.

## Interrupted Run Resume

During a live Tier 3 benchmark, the Benchmark Viewer writes one checkpoint
entry after each observation completes its emulator fit, Sirocco run, and
artifact export. Checkpoints are stored as JSON Lines files in
`benchmark_results/` with names like:

```text
benchmark_partial_tier3_<emulator>_<config_hash>.jsonl
```

The hash includes the emulator path, grid name, selected observations, each
observation's distance prior, flux scale, wavelength range, MLE restart count,
MCMC settings, and Sirocco CPU count. If the browser connection or notebook
session is interrupted before the final report is saved, rerun the same Tier 3
configuration. The viewer loads the matching checkpoint, verifies that each
completed observation still has its posterior and plot-data artifacts,
advances the progress bar, and skips the completed observation fitting and
Sirocco modelling.

When the full benchmark report is saved successfully, Speculate removes the
matching partial Tier 3 checkpoint. The per-observation artifacts remain in the
export directory referenced by the final report.

## Current Outputs

| Output | Scope | Description |
|--------|-------|-------------|
| **Reduced χ²** | Per observation | Emulator posterior-mean fit quality |
| **Sirocco reduced χ²** | Per observation | Full-Sirocco spectrum fit quality using the exported posterior-mean `.pf` |
| **PPC coverage** | Per observation | Fraction of observed pixels that fall inside the 2.5 to 97.5 percentile posterior-predictive envelope |
| **MCMC summary** | Per observation | Posterior summary statistics returned by the Tier 3 MCMC pass |
| **MCMC convergence flag** | Per observation | Whether the Tier 3 MCMC helper reported convergence |
| **Exact inclination** | Per observation | Posterior-mean inclination used as the single Sirocco observer angle |
| **Distance prior** | Per observation | User-entered mean/min/max distance in pc and the converted backend log-scale range |
| **Artifacts** | Per observation | `.pf`, native `.spec`, reduced `.spec`, Sirocco logs, posterior samples/chains, and plot data |

## Corner Plot Views

When a nuisance term was varied, the per-observation corner plot is shown as
two tabs: **Posterior (Auto Range)** and **Marginalised (Auto Range)**. The
marginalised tab hides the GP covariance and Chebyshev nuisance terms
(`cheb_1`, `GP log_amp`, `GP log_ls`) — still sampled, just not displayed — so
the physical grid parameters plus Av and Distance are easier to read. Tier 3
has no full-prior-range view, so only the auto-range variants are offered.

## Cornerplot Data Export

The Tier 3 per-observation explorer includes an **Export Cornerplot Data** button. It exports one dataset for each observation with a valid posterior artifact, not only the observation currently selected by the slider. If an observation's posterior artifact has been moved or deleted, the export skips that observation and reports it in the warning message.

Each exported dataset contains:

- retained post-burn, post-thin MCMC samples loaded from `tier3_<observation_stem>_posterior.npz`
- displayed parameter labels and internal labels when present in the artifact
- posterior summary statistics, convergence state, exact inclination, and fit metrics
- paths to the Tier 3 artifacts used to reconstruct the viewer plots
- cornerplot settings such as quantiles, contour levels, and title format

Bundle pattern:

```text
exports/benchmark_tier3_cornerplots_YYYYMMDD_HHMMSS/
	manifest.json
	001_tier3_<observation_stem>/
		samples.csv
		metadata.json
```

## What Tier 3 Is Not

- It is **not** a truth-recovery benchmark like Tier 2.

## Behind The Scenes

The posterior predictive check draws up to 100 posterior samples by default,
evaluates the model flux for each one, and measures what fraction of the
observed flux points lie inside the resulting 95% predictive envelope.

The `.pf` export uses the posterior mean of the emulator grid parameters.
If the emulator includes an inclination parameter (`param9`, `param10`, or
`param11`), Tier 3 replaces the template observer list with exactly one
`Spectrum.angle(0=pole)` value at the posterior-mean inclination and sets
`Spectrum.no_observers` to `1`. `Spectrum_cycles` is left unchanged because
it controls spectral Monte Carlo cycles, not the number of observer angles.
After Sirocco finishes, the comparison spectrum is put through the same fitted
`Av`, `log_scale`, and Chebyshev continuum terms used by the emulator best fit
before plotting or computing Sirocco χ².

Sirocco is launched as:

```bash
sirocco -p tier3_observation.pf
```

or, when more than one CPU is selected:

```bash
mpirun -np <N> sirocco -p tier3_observation.pf
```

The CPU control defaults to half of the detected system CPUs.

While Sirocco is running, Speculate monitors the live `tier3_*.sig` signal
file written by Sirocco and updates the Tier 3 progress text with the current
ionization cycle. Once ionization finishes, the same progress text reports
the current spectrum cycle. This monitoring is best-effort; if the signal file
is not created yet, the run continues and the viewer waits for the next update.

## Artifact Layout

Each live benchmark creates a matching report and export directory:

```text
benchmark_results/benchmark_report_live_<timestamp>.json
exports/benchmark_report_live_<timestamp>/
```

Each Tier 3 observation then gets its own child directory:

```text
exports/benchmark_report_live_<timestamp>/<observation_stem>/
```

That directory contains the exported `.pf`, Sirocco setup/run logs, the live
Sirocco `.sig` signal log, native `.spec`, reduced `.spec`, posterior samples/chains, and plot-data
arrays. The main saved artifacts are:

```text
tier3_<observation_stem>_posterior.npz
tier3_<observation_stem>_plot_data.npz
tier3_<observation_stem>_summary.json
```

The JSON report stores compact metrics plus references to these
external artifacts so reports remain manageable. When reloading a report,
the Tier 3 explorer reconstructs the corner plot, best-fit plot with the
Sirocco overlay, PPC envelope, metric table, and posterior summary from
those artifact paths. The Sirocco overlay is resampled onto the best-fit
data/emulator wavelength grid before plotting when the wavelength ranges
overlap. If the export directory has been moved or deleted,
the viewer reports the missing artifact instead of rerunning Tier 3.
