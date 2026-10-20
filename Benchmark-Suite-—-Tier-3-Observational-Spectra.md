# Benchmark Suite — Tier 3 Observational Spectra

Measure observational goodness-of-fit and posterior-predictive coverage when no synthetic ground truth is available.

> ← Back to [[Benchmark Suite]]

---

## Overview

Tier 3 is the realistic-data check. It reads each observation from CSV or TXT,
trims it to the **Tier 3 Fitting Wavelength Range (Å)** selected in the runner,
builds a continuum-based
uncertainty when the file lacks an `error` column, and runs the same
MLE-plus-MCMC pipeline used by the [[Inference Tool]]. The MLE stage uses
five restarts by default before the MCMC pass explores the posterior with
64 walkers, 2500 steps, and a 500-step burn-in floor. The Benchmark Viewer
shares the **MLE restarts (Tier 2/3)** and **MCMC steps (Tier 2/3)** controls
between Tier 2 and Tier 3; Tier 3 keeps the inference-style 64-walker and
500-burn-in defaults fixed.

The **Flux Transform** control always starts at `linear`; selecting another
emulator does not reinterpret the observation automatically. Bundled `CV:`
spectra are listed only for CV emulators and bundled `AGN:` spectra only for
AGN emulators. Untagged user-uploaded observations remain selectable with
either family.

CSV and TXT files must be UTF-8 text, with columns separated by commas, tabs, or spaces. Use case-insensitive `WAVELENGTH` and `FLUX` headers, with optional `ERROR`. Without headers, provide exactly two or three numeric columns in that order. Blank lines and lines beginning with `#` are allowed. The loader sorts rows by wavelength and does not convert units.

Upload or delete observations through [[Quick Fit — Stage 3 Inference]], [[Inference Tool — Stage 1 Setup & Data Loading]], or [[Grid Inspector]]. Quick Fit, Inference, Grid Inspector, and the Tier 3 benchmark picker use the same `observation_files/` directory within an installation. If another notebook is already open, reload it to see files added or removed elsewhere.

Because Tier 3 fits real observations, every nuisance parameter carries physical
information. By default, the Tier 3 MCMC samples **all** nuisance parameters —
extinction (`Av`), distance (`log_scale`, under its distance prior), continuum
tilt (`cheb:1`), and the GP covariance terms. Expect default Tier 3 MCMC runs to
explore a higher-dimensional posterior than fits that freeze nuisance parameters.

Selecting **Tier 3** in the runner also shows separate **Tier 3 Freeze Controls**
for MLE and MCMC. Every grid and nuisance parameter is unchecked and free by
default. An MLE selection holds that parameter at its benchmark starting value;
for distance, this is the selected observation's distance-prior mean. An MCMC
selection holds the parameter at its post-MLE value. The two selections are
independent, so a parameter may be fixed during optimisation and sampled during
MCMC, or optimised first and then fixed for MCMC. One pair of freeze selections
applies to every observation in the live Tier 3 run.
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
Priors** configurator, a **Tier 3 Inclination Priors** configurator for the
recognised demo files, and an **Enable fixed local covariance kernels
(adds 1 MLE pre-fit)** checkbox beside the observation selector. Each selected observation has its
own controls whose labels follow the source-table uncertainty convention:

- a quoted value with `±` uses a **Normal** prior and shows **Mean** plus the
  quoted **1σ** uncertainty
- a quoted lower–upper range uses a **Uniform** prior and shows **Start**,
  **Min**, and **Max**

Recognised filenames use the shared Table A1 catalogue:

| Observation | Distance prior | Inclination prior |
|-------------|----------------|-------------------|
| IX Vel | Normal, 90.36 ± 0.15 pc | Normal, 57 ± 2° |
| RW Sex | Normal, 223.12 ± 1.23 pc | Uniform, 28–40° |
| RW Tri | Normal, 306.08 ± 2.09 pc | Normal, 72.5 ± 2.5° |
| UX UMa | Normal, 291.95 ± 1.34 pc | Normal, 71.0 ± 0.6° |
| V3885 Sgr | Normal, 128.97 ± 0.57 pc | Uniform, 45–70° |
| FeLoBAL composite | Normal, 100 ± 0.01 pc | Uniform, 70–85°; start 77° |
| LoBAL composite | Normal, 100 ± 0.01 pc | Uniform, 70–85°; start 77° |
| non-BAL composite | Normal, 100 ± 0.01 pc | Uniform, 10–25°; start 17° |
| HiBAL composite | Normal, 100 ± 0.01 pc | Uniform, 10–85°; start 55° |
| HiLoBAL composite | Normal, 100 ± 0.01 pc | Uniform, 10–85°; start 55° |

Normal distance priors are defined in parsecs, restricted to positive
distances, and transformed exactly into backend `log_scale`, including the
probability-density Jacobian, as in the Inference Tool. The centre and sigma
specify the Normal before truncation at zero. Their finite ±2σ values are
display metadata, not hard support. Optimiser and plot ranges use the
transformed quantiles covering the same probability as a Normal ±4σ interval.
Saved metadata identifies the exact transformation. Unknown observations
default to a Normal 100 ± 5 pc prior, displayed as 90–110 pc.

Normal inclinations retain the quoted Gaussian density; the existing optimiser
uses its standard finite Normal search range. Uniform inclination ranges are
intersected with emulator coverage (RW Sex therefore uses the grid's 30° lower
edge). For a range-only CV constraint, **Start** is the midpoint. The AGN
composites use the explicit starts shown in the table. In either case,
**Start** does not add a preferred point inside the Uniform density.
Unrecognised observations keep the
generic emulator prior. Emulators without a trainable inclination axis keep
their registered fixed observer angle.

The AGN composites are pre-continuum-normalised. In
`continuum-normalised` mode, Tier 3 fixes Distance at the neutral 100 pc
emulator reference; the tight 100 ± 0.01 pc controls preserve that assumption
in the displayed prior and saved run metadata.

When local covariance is enabled, Tier 3 performs a two-pass MLE. The first
pass identifies coherent, same-sign residual regions. Each region supplies at
most one bounded kernel centre and a data-driven velocity width; sub-pixel
duplicate centres are discarded. Accepted kernels are inserted as fixed
`local_cov` terms. Detection uses the diagonal of the complete pre-local
covariance, including observational, emulator, and global-GP uncertainty.
Accepted amplitudes add only the remaining variance required for a 3σ placement
target, avoiding duplicate down-weighting where emulator uncertainty is already
large. The second MLE pass is the reported fit used by MCMC. These kernels are
not sampled by MCMC and are not exported to the Sirocco `.pf`; they are
likelihood-side nuisance terms for observational model-data mismatch.

Tier 3 is **not** a truth-recovery benchmark; the truth is unknown.
Instead, it now performs a strict full-Sirocco verification step: the
posterior-median parameters are exported to a Sirocco `.pf`, Sirocco is run,
the generated `.spec` is reduced to the columns Speculate uses, and the
resulting Sirocco spectrum is compared with the observation and emulator
posterior-median model.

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
observation's distance and inclination priors, flux scale, wavelength range,
MLE restart count, MLE and MCMC freeze selections, MCMC settings, Sirocco CPU
count, whether Tier 3 local covariance kernels were enabled, and the summary
format version. Older checkpoints without the current format are not reused. If the browser
connection or notebook session is interrupted before the final report is saved,
rerun the same Tier 3 configuration. The viewer loads the matching checkpoint,
verifies that each completed observation still has its posterior and plot-data
artifacts, advances the progress bar, and skips the completed observation
fitting and Sirocco modelling.

When the full benchmark report is saved successfully, Speculate removes the
matching partial Tier 3 checkpoint. The per-observation artifacts remain in the
export directory referenced by the final report.

## Choosing Mean Or Median

The viewer's **Report posterior means / medians** switch, below the
**MCMC steps (Tier 2/3)** slider, updates the parameter table, corner markers,
emulator spectrum/residuals, reduced χ² and observer angle together. Off reports
medians (the default); on reports means, and the label follows this setting.
Both emulator models are cached after the original MCMC run;
the switch does not resample or launch Sirocco. Distance is summarised in pc
before converting the chosen value back to the backend flux scale. Log-labelled
grid axes remain in log coordinates. Percentile bounds and the PPC band are
unchanged by the switch.

The initial benchmark runs Sirocco at the median parameter point. A median Sirocco
spectrum and its comparison metrics are hidden when mean is selected.
**Export mean .pf** writes the mean parameter file; **Run Sirocco for
posterior mean** explicitly runs it and adds the matching overlay and metrics.
Equivalent median controls are available when median is selected. These actions
use the retained point, including frozen parameters, without another MCMC run.
Selected-summary simulations use a `mean/` or `median/` subdirectory beside the
observation's original artifacts. Sirocco execution controls are local only.

Use **Save report with selected summary** after a new comparison to retain it
and the current selection in a new JSON report. Keep the referenced artifact
directory with the report. The original posterior NPZ keeps backend samples;
the plot-data NPZ stores both model spectra. Exported corner samples use the
same displayed coordinates as the corner plot.

Legacy reports without both caches remain readable for posterior summaries.
Missing summary spectra, metrics and parameter files are reported as
unavailable; they are never replaced with a curve from the other summary.

## Current Outputs

| Output | Scope | Description |
|--------|-------|-------------|
| **Reduced χ²** | Per observation | Emulator fit quality at the selected parameter summary |
| **Sirocco reduced χ²** | Per observation | Full-Sirocco fit quality for a matching summary run; unavailable until that simulation exists |
| **PPC coverage** | Per observation | Fraction of observed pixels that fall inside the 2.5 to 97.5 percentile posterior-predictive envelope |
| **MCMC summary** | Per observation | Posterior summary statistics returned by the Tier 3 MCMC pass |
| **MCMC convergence flag** | Per observation | Whether the Tier 3 MCMC helper reported convergence |
| **Freeze settings** | Per observation and run config | Requested MLE/MCMC settings plus the parameters and post-MLE values actually fixed during sampling |
| **Exact inclination** | Per observation | Selected summary inclination used as the single Sirocco observer angle |
| **Distance prior** | Per observation | Distribution kind, user-entered mean/σ or start/min/max in pc, and the converted backend log-scale parameters |
| **Inclination prior** | Per observation | Distribution kind, published Normal or Uniform inputs, and the applied optimiser range |
| **Local covariance** | Per observation | Whether local kernels were enabled and how many fixed kernels were added |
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

- retained post-burn, post-thin MCMC samples loaded from `tier3_<observation_stem>_posterior.npz` and converted to displayed coordinates (including distance in pc)
- displayed parameter labels and internal labels when present in the artifact
- posterior summary statistics, convergence state, exact inclination, and fit metrics
- paths to the Tier 3 artifacts used to reconstruct the viewer plots
- selected mean/median statistic, coordinate convention, corner quantiles, contour levels, and title format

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

The initial `.pf` export uses the posterior median of the emulator grid parameters;
exports from the explorer use its selected summary.
If the emulator includes an inclination parameter (`param9`, `param10`, or
`param11`), Tier 3 replaces the template observer list with exactly one
`Spectrum.angle(0=pole)` value at the posterior-median inclination and sets
`Spectrum.no_observers` to `1`. `Spectrum_cycles` is left unchanged because
it controls spectral Monte Carlo cycles, not the number of observer angles.
Both the initial and selected-summary Sirocco runs apply emulator smoothing
when the emulator filename identifies a smoothed model. After Sirocco finishes,
the comparison spectrum is put through the same fitted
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
