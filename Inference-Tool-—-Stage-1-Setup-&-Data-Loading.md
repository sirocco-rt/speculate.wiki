# Inference Tool — Stage 1 Setup & Data Loading

Load the emulator and the spectrum that the rest of the inference pipeline will use.

> ← Back to [[Inference Tool]]

---

## Overview

Stage 1 is the data-and-emulator setup step. It scans
`Grid-Emulator_Files/` for trained emulator NPZs, lets you pick the grid
dataset and a specific trained emulator within it, and then attaches
either an uploaded observation or a paired test-grid validation
spectrum. The wavelength slider is constrained to the emulator's own
wavelength support (inset by 10 Å). The observation flux transform starts at
`linear` and remains an explicit user choice because an uploaded spectrum may
already be pre-processed.

This stage is local-only.

## Workflow

1. **Choose a grid dataset** from the discovered emulator stems.
2. **Choose a trained emulator** for that grid.
3. **Pick a data source**: uploaded observation or paired test-grid spectrum.
4. **Set the observation flux transform and wavelength window**.
5. **Check the preview chart** before moving to Stage 2.

## Grid And Emulator Selection

| Control | What it does |
|---------|---------------|
| **Select Grid Dataset** | Scans `Grid-Emulator_Files/` for unique grid stems before `_emu_` |
| **Select Trained Emulator** | Lists only `_emu_` files that start with the selected grid stem |
| **Load Emulator** | Reads the selected NPZ from disk and attaches it to the notebook |
| **Parameter Key** | Parses parameter digits from matching filenames and maps them to friendly parameter names |

When `speculate_cv_no-bl_grid_v87f` is present in `Grid-Emulator_Files/` it is preselected as the default grid; otherwise the first grid in alphabetical order is used. Switching the grid or emulator dropdown clears any previously loaded emulator and releases its GPU caches before you load the new one.

The **Load Emulator** button is deliberate. The dropdowns only select a file path; nothing heavy happens until you click Load. The load itself is relatively light — the large per-component Cholesky / V₁₁ caches are populated lazily on the first inference call (Stage 3 MLE), at which point the emulator decides between a fast cached path and a memory-efficient streamed path based on currently free VRAM (see [[Training Tool]] for the size estimate).

The parameter-key logic also applies current CV grid conventions:

- inclination variants 9, 10, and 11 are always added for CV grids
- boundary-layer parameters 7 and 8 are added unless the grid name includes `_no_bl_` or `_no-bl_`

## Data Sources

### Observation File

Open the **Observation file format** info accordion beneath the upload area for a short guide to the accepted format. It starts collapsed.

The **Format guide** tab lists the format rules. The **CSV**, **TXT (spaces)**, **TXT (tabs)**, and **No headers** tabs each show a small synthetic example and a **Download example** button for that file.

CSV and TXT files must be UTF-8 text, with columns separated by commas, tabs, or spaces. Use case-insensitive `WAVELENGTH` and `FLUX` headers, with optional `ERROR`. Without headers, provide exactly two or three numeric columns in that order. Blank lines and lines beginning with `#` are allowed. The loader sorts rows by wavelength and does not convert units.

Uploads are validated before saving to `observation_files/`; an invalid upload does not replace an existing file. After a successful upload, the file list refreshes. Select any uploaded file in the dropdown and click **Delete Selected** to remove it; the list then refreshes again. This also works for malformed files already on disk. The button is disabled for an empty selection and for all bundled CV and AGN demos, which also cannot be overwritten by an upload.

The upload widget’s **Click to clear file** link also deletes the file successfully saved by that upload box and refreshes the observation list. It targets that upload even when a different observation is selected in the dropdown. Clearing a rejected upload leaves existing files and bundled demos untouched.

Bundled `CV:` demonstrations are shown only for CV grids, and bundled `AGN:` demonstrations only for AGN grids. Untagged uploaded filenames remain available for either family. Test-grid data is separate from the observation delete controls.

Quick Fit, Inference, Grid Inspector, and the Tier 3 benchmark picker use the same `observation_files/` directory within an installation. If another notebook is already open, reload it to see files added or removed elsewhere.

If an observation file has an `error` column, that uncertainty is used. If it does not, the notebook builds a continuum-based fallback uncertainty internally.

### Test Grid (Validation)

- The paired validation grid path is derived by replacing `_grid_` with `_testgrid_` in the selected grid name.
- Stage 1 reads `run*.spec` files from `sirocco_grids/<paired-test-grid>/`.
- The inclination selector exposes 30° to 85° in 5° steps.
- Synthetic validation spectra receive the fixed `synthetic_sirocco_continuum` uncertainty path.
- If `grid_run_lookup_table.parquet` is present, Stage 1 loads ground-truth parameters for later comparison.

Ground-truth values are converted into the emulator parameterisation before later stages display them. The current conversion includes:

- `disk.mdot` in `log10`
- `wind.mdot` as the wind-to-disk ratio
- `KWD.d` in `log10`
- `KWD.acceleration_length` in `log10`
- inclination from the selected test-grid angle

## Flux Transform And Wavelength Range

| Control | Current behaviour |
|---------|------------------|
| **Observation Flux Transform** | Options are `linear`, `log`, and `continuum-normalised` |
| **Wavelength Range** | Bounded by the emulator wavelength range, inset by 10 A on each edge |
| **View Selected Spectrum** | Rebuilds the preview on the chosen transform and wavelength window |

The starting choice is always `linear`. Select `log` or
`continuum-normalised` manually when the observation needs that transform;
changing the emulator does not alter the observation setting.

## Preview Behaviour

The preview chart shows the current spectrum after the selected wavelength crop and flux transform. When the source data already includes an `error` column, the chart also draws a propagated uncertainty band. If the notebook is using a fallback sigma instead, the fit stages still use that fallback, but the preview does not draw the band.

## Troubleshooting

- **No grids appear**: `Grid-Emulator_Files/` does not currently contain matching emulator files.
- **No test grid is available**: the paired `_testgrid_` directory does not exist under `sirocco_grids/`.
- **The observation file cannot be read**: check the CSV/TXT column layout above and the displayed error. Previously saved malformed uploads can still be selected and removed with **Delete Selected**.
- **The preview range looks clipped**: the wavelength slider is intentionally limited to the emulator wavelength support.
