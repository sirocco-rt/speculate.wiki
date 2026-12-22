# Model Downloader

Download Sirocco spectra or pre-trained models from HuggingFace for local use.

---

## Overview

To fit an observation, go straight to **Pre-trained Emulator Models**. One emulator covers a range of physical parameters. To inspect an individual Sirocco calculation or train a model, start with **Select Dataset**. Each run file contains spectra for several viewing angles.

## Availability

| Mode | Access |
| --- | --- |
| Local install | Open **Model Downloader** at `/downloader`. |
| HuggingFace Space | Locked in the sidebar. [[Quick Fit]] fetches its own pre-trained models. |

## Workflow

### Decide what to download

| Task | Choose |
| --- | --- |
| Fit an observation with a saved emulator | **Specific model**. Choose a trained `.npz` file using the filename guide below. No raw grid is needed. |
| Inspect the parameters of one simulation | **Specific file**. Check the lookup preview before downloading. The local inspector can still offer rows for files you have yet to extract. |
| Browse a whole grid or train across all its physical axes | The production dataset, **All files** and **Download & Decompress** |
| Validate locally in Inference or Tier 2 | The paired `_testgrid_` dataset and **Download & Decompress**. Quick Fit can retrieve individual test runs on demand. |
| Run Tier 1 | Start with a GP emulator and its matching processed grid. To build a missing processed grid, use the extracted production data and **Test PCA Reconstruction** in [[Training Tool]]. |

### Spectral grids

1. **Select a dataset** lists Sirocco-rt datasets whose names contain `grid`. The first result is selected.
2. Leave **What would you like to download?** on **All files** or choose **Specific file**. **Select file** lists `run<number>.spec.xz` archives in numerical order and starts on the first run.
3. For a single file, check its parameters. The preview matches **Run Number** in `grid_run_lookup_table.parquet` to the filename. Check the file count and destination before starting. A dataset matching the downloader’s name filter may lack a training interface. Check [[Grid Inspector — Available Grids]] before downloading it for training.

### Pre-trained Emulator Models

The default is **All models**. For a first fit choose **Specific model**.

| Selection | What you receive | When this is useful |
| --- | --- | --- |
| **Specific model** | The file in **Select model**, initially the first entry | You have identified the grid, band and inclination coverage of the required fit. |
| **All GP emulators** | Files tagged `_emu_` | You want to compare GP fits or benchmarks across the available configurations. |
| **All Quick Fit models** | Neural networks, ensembles and grid interpolators | You want the published Quick Fit choices available locally. |
| **All models** | All recognised models from the repositories that responded | You need both families of fitting tools. |

### Which model should I download?

Choose the grid for your target first. For a cataclysmic variable (CV), use the boundary-layer grid if you want to vary the boundary-layer emission. Check that the model includes those axes. The grid name alone tells you little about which parameters you can fit.

| Filename contains | Open in | What it provides |
| --- | --- | --- |
| `_emu_` | [[Inference Tool]] or [[Benchmark Suite]] | A Gaussian process (GP) for fitting with correlated residuals and sampling the posterior. |
| `_qfgi_` | [[Quick Fit]] | Linear interpolation of the principal component weights between neighbouring simulations. |
| `_qfnn_` | [[Quick Fit]] | A single neural network for a χ² fit. |
| `_qfnn-ensemble_` | [[Quick Fit]] | Several networks. Separate member fits show how sensitive the result is to the choice of network. |

### Read the rest of the filename

Read the fields after the model type from left to right.

| Field | What to check |
| --- | --- |
| Parameter numbers | These are the varying axes in increasing order. For a CV, `1234569` means axes 1–6 and sparse inclination. `12345611` ends with the full inclination axis, 11. Check [[Grid Inspector — Available Grids]] for the values. |
| Flux scale and smoothing | `linear` and `log` retain the continuum slope. `continuum-normalised` divides it out. The optional `_smooth` records Gaussian smoothing, which can broaden narrow lines. |
| Fixed angle | A tag such as `_55inc` restricts the model to 55°. To allow for an uncertain inclination, choose a model with a varying angle. |
| Band and component count | `850-1850AA` gives the band in Å. `10PCA` means ten principal components. GP names use the requested limits and Quick Fit names use rounded stored wavelengths. Both fitting tools exclude 10 Å at each end. |

Check the file count and click **Download Selected Models**. **Already present** means the downloader found the same filename and skipped it. The contents can differ. The filename omits the GP kernel, for instance.

Before loading a GP, check the memory estimate in [[Inference Tool — Stage 1 Setup & Data Loading]]. The emulator builds additional arrays in memory when you use it.

## Controls

**Extraction replaces existing spectra of the same name.** Keep any modified copies separately before extracting.

| Grid action | Result |
| --- | --- |
| **Download & Decompress** | Cache the selected archives, copy auxiliary files and extract the spectra. |
| **Download Only** | Cache the archives and copy auxiliary files. Spectra remain compressed. |
| **Decompress Downloaded Files** | Retrieve the selected archives through the Hub and extract them. This can download missing files, including auxiliary files. |

### Where is the spectrum I just downloaded?

**Download Only** puts the compressed `.spec.xz` files in the HuggingFace cache. Seeing a lookup table under `sirocco_grids/` tells you which calculations exist, but a spectrum is ready to open locally only after extraction.

Use **Decompress Downloaded Files** to extract your selection. For unrestricted browsing in [[Grid Inspector]], extract the whole dataset. Otherwise, check the selected row against the run numbers you extracted.

## Outputs

- Extracted spectra go to `sirocco_grids/<dataset>/run<number>.spec`. Auxiliary files exclude `README.md` and `.gitattributes`.
- Models come from `Sirocco-rt/speculate_cv_emulators` and `Sirocco-rt/speculate_agn_emulators`. The downloader copies them to `Grid-Emulator_Files/` and skips existing filenames. Check **Downloaded**, **Already present** and **Failed**.

## Troubleshooting

A failed lookup preview does not prevent a download. If a spectrum is missing, check individual error messages even after **Complete!** appears. If the model list looks incomplete, check access to both model repositories. Results from one can appear when the other is unavailable.

## References

[Sirocco-rt on HuggingFace](https://huggingface.co/Sirocco-rt) · [[Grid Inspector]] · [[Training Tool]]
