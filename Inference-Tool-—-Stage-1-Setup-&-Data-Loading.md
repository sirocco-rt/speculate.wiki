# Inference Tool — Stage 1 Setup & Data Loading

Load a GP emulator and set the wavelength and flux scale for the fit.

> ← Back to [[Inference Tool]]

---

## Overview

Load the emulator first. **Wavelength Range (Å)** will then show which part of your observation you can fit. Check that it contains the lines and adjacent continuum you need.

## Availability

| Mode | Access |
| --- | --- |
| Local install | Use an observation or an extracted test simulation. |
| HuggingFace Space | The Inference Tool is locked. |

## Workflow

1. Choose **Select Grid Dataset**. The initial preference is `speculate_cv_no-bl_grid_v87f`, then the first grid alphabetically.
2. Choose a file under **Select Trained Emulator**, check the memory estimate and click **Load Emulator**. Expand **Parameter Key** to interpret the axis numbers. The key can include grid axes absent from the selected model. After changing model, load the new selection explicitly.
3. Choose a **Data Source**. Check the preview before continuing to [[Inference Tool — Stage 2 Parameter Configuration]].

### Observation File

This is the default source. Under **Select Observational Spectrum**, 0.6.0 starts on the first available file. For AGN grids the **development version** selects the HiBAL composite first if present. Check the name in **Data Loaded**.

For your own data, see **File format** in [[Quick Start]]. You can keep the observed wavelength samples. The GP model resamples its prediction to match them. Resolve duplicate wavelengths first. The smallest fractional spacing sets the internal grid spacing and duplicates make that spacing zero.

**Give each reduction a distinct filename.** A valid upload replaces an earlier upload of the same name in `observation_files/`. Upload one CSV or TXT file and select it. The list includes the matching demonstrations and all untagged uploads. **Clear** deletes the file saved by the upload box. **Delete Selected** removes the selected upload. Bundled demonstrations are protected.

### Test Grid (Validation)

Choose **Select Test Simulation** from `sirocco_grids/<paired-test-grid>/`. **Inclination (°)** starts at 55°. CV files offer 30° to 85° in 5° steps. AGN files offer 10°, 25°, 40°, 55°, 70° and 85°.

Check the **Run Number** in `grid_run_lookup_table.parquet`. When all fitted axes match, **Export ground truth to parameter playground** sets the preview to the known inputs, 100 pc, zero extinction and zero tilt.

**CV boundary-layer models in 0.6.0.** If the model includes axis 7 or 8, avoid this export. The table contains luminosity and temperature. Set the [[fractions|Grid-Inspector-—-Available-Grids]] by hand for a visual check.

### Why can I select an angle the emulator cannot fit?

The angle selector reads a flux column from the test spectrum. The emulator has its own trained limits. The CV test spectra extend to 85°, while a sparse CV emulator covers 30°–80°. The optimiser cannot recover an angle outside that range.

For a recovery test, match the angle to the model's coverage. A fixed-angle model needs the corresponding test column. Check any physical axes omitted at training as well. See [[Grid Inspector — Available Grids]].

## Controls

**Wavelength Range (Å)** starts 10 Å inside both emulator limits, with 1 Å steps. With an observation but no loaded emulator, the slider uses the data range.

### Observation Flux Transform

| Emulator | Input and setting |
| --- | --- |
| Linear | Supply fluxes and uncertainties in linear units. Leave **linear** selected. |
| Log | Supply linear fluxes and uncertainties and choose **log**. Inspect any non-positive fluxes before fitting. |
| Continuum-normalised | Choose **continuum-normalised** for the original spectrum. Choose **linear** to pass through data already divided by the continuum, including the errors. Check the distance setting in [[Inference Tool — Stage 2 Parameter Configuration]]. |

In **0.6.0** all three choices are available. This control also sets how the model applies extinction and distance scaling. In the **development version** the menu offers **linear** and, if different, the emulator's training scale. Both versions start on **linear**.

## Outputs

**Emulator Loaded** gives the parameter count, wavelength coverage and PCA count. **Data Loaded** identifies the input and shows how many points fall in the selected window.

Expand **View Selected Spectrum**. The preview updates with the wavelength interval and transform. It shows an uncertainty band when there is an error column, including the one generated for test spectra.

- **Errors.** Finite positive errors take precedence. Missing, non-finite or non-positive values are replaced by 5% of the estimated continuum for observations and 2% for synthetic Sirocco spectra. Remove flagged rows before uploading.
- **Log flux.** Positive fluxes use $\log_{10}F$. For zero or negative values the transform uses $\log_{10}(|F|+10^{-30})$, which loses the sign. Errors are divided by $|F|\ln 10+10^{-30}$.
- **Continuum division.** Both flux and error are divided by the same positive continuum. Inference fits a quadratic in log wavelength and log flux, with 3σ clipping for up to five iterations. Quick Fit fits its observed continuum in linear coordinates. If the profiles differ, compare the same wavelength interval and check the continuum on both sides of the line.

## Troubleshooting

**I can select a grid but there are no emulators.** The grid list includes recognised production and test directories under `sirocco_grids/` as well as files under `Grid-Emulator_Files/`. The second list requires a matching `_emu_` file ending in `.npz`. A processed grid on its own is insufficient.

**No test simulation appears.** If the test list is empty, extract the paired grid's `.spec` files locally. Confirm that **Data Loaded** names the test run and angle before proceeding. With no selected run, the notebook can still load a selected observation.

## References

[[Model Downloader]] · [[Grid Inspector — Available Grids]] · [[Quick Fit — Stage 3 Inference]]
