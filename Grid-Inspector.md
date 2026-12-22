# Grid Inspector

Compare Sirocco calculations and see how a change in viewing angle or wind parameters affects the spectrum.

---

## Overview

A single Sirocco calculation can give you a dozen different spectra. The wind has the same density and velocity structure in each of them. What changes is the observer's line of sight.

In Grid Inspector you can keep one spectrum on the plot while you change the inclination. You can also hold the inclination fixed and change the wind. It is worth trying both experiments before deciding which parameters to vary in a fit.

## Availability

| Mode | Where the spectra come from |
| --- | --- |
| Local install | **Select Local Grid** lists non-hidden directories in `sirocco_grids/`. It starts on the first one found. The inspector reads extracted `run*.spec` files and tries to fetch a missing lookup table from HuggingFace. |
| HuggingFace Space | **Select Grid Dataset** starts on `speculate_cv_bl_grid_v87f`. The list includes registered production and test grids. Spectra are retrieved on demand. |

## Workflow

### Compare viewing angles

1. Choose a grid and expand **Grid loaded** to check its parameters and observer angles.
2. Choose a **Run File Index** and an **Inclination Angle**. Set **Wavelength Range (Å)** to include the line and the continuum on either side.
3. Click **Pin Grid Spectrum**. Leave **Show Fixed Spectra** on and change the inclination. Both spectra now come from the same calculation.
4. Use **linear** to compare flux at 100 pc. Switch **Flux Scale** to **continuum-normalised** to compare the contrast of each line against its local continuum. Keep the wavelength limits fixed because they determine the continuum fit.

![At 30° the peak near 1243 Å has the highest flux. At 80° it stands furthest above the local continuum.](images/inclination.png)

*The same wind seen at three inclinations. Near 1243 Å the continuum fades more rapidly with inclination than the emission peak. The lower panel shows why a line can appear more prominent in a fainter spectrum.*

The spectra come from `run364.spec` in `speculate_cv_no-bl_grid_v87f` with **Smooth Data** on. Each panel shows flux density or a flux ratio at each wavelength. Measuring the integrated line flux requires subtracting the continuum and integrating across the profile.

### Change a physical parameter

Pin the current spectrum and keep the angle fixed. Change one value in the parameter menus. The inspector finds runs with that value and favours matches to the remaining parameters in column order. On a grid with missing combinations, another parameter may have moved as well. Check the other values before attributing a change in the profile to the parameter you chose.

### Add an observation

For your own data, check **Observation file format** or see **File format** in [[Quick Start]]. Use a distinct filename. A valid upload replaces an earlier file of the same name. **Clear** deletes the file saved by the upload box, even if you have since selected another observation.

Choose **Select Observational Spectrum** and tick **Show Observational Spectra**. A linear overlay shows the model at 100 pc and the observed flux as supplied. Use [[Quick Fit]] or [[Inference Tool]] to include a distance correction.

In the **development version**, an AGN grid initially selects the HiBAL composite (`AGN:hibal_qso_composite.csv`) if present, otherwise the first available file.

## Controls

| Control | How to use it |
| --- | --- |
| **Run File Index** | Drag or type a row number starting at 0. The lookup table's `Run Number` identifies the file. |
| **Inclination Angle** | Initially the first angle in the header. A label such as `A30P0.50` denotes 30° and orbital phase 0.50. |
| **Wavelength Range (Å)** | The limits move in 1 Å steps and exclude 10 Å at each end of the raw range. |
| **Flux Scale** | **linear** is the default. **log** replaces non-positive fluxes with 10⁻³⁰ before taking log₁₀. **continuum-normalised** fits a continuum to each displayed interval. |
| **Smooth Data** | On initially. The Gaussian width is two samples, so different sampling in two spectra gives a different smoothing width in Å. Switch it off to inspect narrow structure. |
| **Dimensionless Data** | Off initially. Divides each displayed trace by its mean and centres it on zero. A sloping continuum can still be present. |
| **Show Current Spectrum**, **Show Fixed Spectra**, **Show Grid** | All start on. The observation overlay starts off. |
| **Clear All** | Removes the pins. Each pin records a row and angle, so clear the pins before changing grids. |

### How do I compare line depths?

Choose **continuum-normalised**. A value of 1 lies on the fitted continuum and 0.5 means that half the continuum flux remains at that wavelength. The inspector fits a quadratic in log wavelength and log flux to each spectrum, clipping outliers at 3σ for up to five iterations. If a broad trough fills most of the window, widen it to include continuum on both sides and check how the depth changes.

**Dimensionless Data** divides by a single band mean and shifts the trace to zero. Leave it off to read flux as a fraction of the local continuum.

## Outputs

Trace labels give the row and inclination. Pinning a spectrum and changing the display leave the original fluxes unchanged. The training and fitting tools have their own settings.

Uploads are saved in `observation_files/`. **Delete Selected** removes the selected upload. Demonstrations are protected and filtered by grid family.

## Troubleshooting

If you can see the parameter values but the spectrum will not load, check which runs you extracted. **Grid loaded** counts rows in `grid_run_lookup_table.parquet`. A single-file download can supply that entire table together with just one of the spectra.

## References

[[Grid Inspector — Available Grids]] · [[Model Downloader]] · [[Training Tool]] · [Sirocco spectrum files](https://sirocco-rt.readthedocs.io/en/latest/output/spectrum_files.html)
