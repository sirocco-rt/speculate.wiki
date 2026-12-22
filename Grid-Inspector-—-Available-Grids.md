# Available Grids

Choose a cataclysmic variable (CV) or active galactic nucleus (AGN) grid and check its viewing angles.

> ← Back to [[Grid Inspector]]

---

## Overview

The two CV grids describe winds from discs around white dwarfs. They share six wind and disc parameters. The larger grid also allows a boundary layer to radiate. The AGN grid varies the central mass and expresses the accretion rate as a fraction of the Eddington rate. An axis number therefore means very little until you know which grid you are using.

Each row of the production grid specifies a physical model. The CV grid without a boundary layer has three choices on each of six axes, giving $3^6=729$ runs. Each run supplies 12 viewing angles. An emulator trained on all of them therefore uses 8,748 spectra. This distinction matters when estimating how much memory a fit will need.

## Availability

| Mode | Grid list |
| --- | --- |
| Local install | Non-hidden directories under `sirocco_grids/`, including any extracted test grids. |
| HuggingFace Space | The three registered production grids and their paired test grids. |

## Workflow

Select a production grid to explore the combinations available for training. Use its paired test grid to ask how well a trained model reproduces simulations that were left out of training. The last column counts the physical combinations in the full production grid.

| Family | Production grid | Paired test grid | Combinations |
| --- | --- | --- | ---: |
| CV with boundary layer | `speculate_cv_bl_grid_v87f` | `speculate_cv_bl_testgrid_v87f` | 6,561 |
| CV without boundary layer | `speculate_cv_no-bl_grid_v87f` | `speculate_cv_no-bl_testgrid_v87f` | 729 |
| AGN | `speculate_agn_grid_v1.3` | `speculate_agn_testgrid_v1.3` | 1,944 |

## Controls

**Inclination Angle** uses the angles in the file header. The CV grids cover 30° to 85° in 5° steps. AGN angles are 10°, 25°, 40°, 55°, 70° and 85°.

### What do the wind parameters describe?

The grids use the Knigge, Woods & Drew (KWD) prescription. In a cross-section through the disc, extend the streamlines on the upper side backwards. They meet on the rotation axis at a distance $d$ below the disc.

![Sirocco diagram of a biconical wind. Dashed extensions from the inner and outer launch radii meet below the disc.](images/kwd.png)

*The shaded region is the wind. The two angles mark the edges of the cone. The observer's inclination is measured from the vertical axis, with 0° at the pole. Figure from the [Sirocco KWD guide](https://sirocco-rt.readthedocs.io/en/latest/wind_models/kwd.html).*

- **Geometry.** Increasing `KWD.d` at fixed launch radii brings the streamlines closer to the rotation axis. Changing the inclination moves the observer relative to that wind. These are two different ways to alter the line of sight through the outflow.
- **Where the gas enters the wind.** The radial mass-loss exponent controls how the total mass loss is shared across the disc. At zero, equal areas contribute equally. At one, the local mass loss per unit area follows the disc's radiative flux.
- **How the wind accelerates.** The acceleration length sets a distance along a streamline. At one such length the gas has gained a fraction $2^{-\beta}$ of the difference between its launch and terminal speeds, where $\beta$ is the acceleration exponent. At a fixed length, increasing the exponent delays the acceleration.

### Reading the tables

Compare the range you need with the production grid below. Values are given **before** taking logarithms. Bold entries are the values used when training omits that axis. The middle of an editable fit interval can differ from this default.

### CV grids

| Axis | Quantity | Grid values | Fit coordinate |
| --- | --- | --- | --- |
| 1 | Disc accretion rate (M☉ yr⁻¹) | 3 × 10⁻⁹, **10⁻⁸**, 3 × 10⁻⁸ | log₁₀ |
| 2 | Wind mass-loss rate / disc accretion rate | 0.03, **0.1**, 0.3 | Ratio |
| 3 | `KWD.d` in stellar radii | 0.55, **5.5**, 55 | log₁₀ |
| 4 | Radial mass-loss exponent | 0, **0.25**, 1 | Linear |
| 5 | Acceleration length (cm) | 7.25182 × 10⁸, **7.25182 × 10⁹**, 7.25182 × 10¹⁰ | log₁₀ |
| 6 | Acceleration exponent | 0.5, **1.5**, 4.5 | Linear |
| 7 | Boundary-layer luminosity / disc luminosity | 0, **0.3**, 1 | Ratio |
| 8 | Boundary-layer height / white dwarf radius | 0.1, **0.3**, 1 | Ratio |

Only the boundary-layer grid has axes 7 and 8. The menus say luminosity and temperature, but the emulator takes two fractions. An axis 8 value of 0.3 means a height of 0.3 white dwarf radii. The exported temperature depends on both luminosity and emitting area.

> **CV boundary-layer validation in 0.6.0.** The lookup table gives luminosity in erg s⁻¹ and temperature in K. Speculate passes these physical quantities directly to axes 7 and 8, which expect fractions. Importing them into the playground takes both sliders to their upper limits. For a visual check, [[convert the lookup values to fractions|Developer-Notes-—-Adding-New-Grids]] and enter them by hand.

### AGN grid

| Axis | Quantity | Grid values | Fit coordinate |
| --- | --- | --- | --- |
| 1 | Central mass (M☉) | 10⁷, **10⁸**, 10⁹ | log₁₀ |
| 2 | Disc accretion rate / Eddington rate | 0.025, **0.1**, 0.4 | log₁₀ of ratio |
| 3 | Wind mass-loss rate / disc accretion rate | 0.03, **0.3**, 3 | log₁₀ of ratio |
| 4 | Wind filling factor | 0.01, **0.1**, 1 | log₁₀ |
| 5 | `KWD.d` in units of `rstar` | 5, **30**, 180 | log₁₀ |
| 6 | Radial mass-loss exponent | 0, **1** | Linear |
| 7 | Acceleration length in gravitational radii | 750, **7500** | log₁₀ |
| 8 | Acceleration exponent | 1.5, **3.5** | Linear |

Enter the wind-to-disc mass-loss ratio directly for a CV and take its base-10 logarithm for an AGN. Check both the family and axis before copying a lookup value into a fit.

### Which inclinations does a trained model include?

| Family and axis | Training angles | What to bear in mind |
| --- | --- | --- |
| CV 9, sparse | 30°, 55°, 80° | Default for GP training. |
| CV 10, intermediate | 30°, 40°, 50°, 60°, 70°, 80° | A prediction at 55° lies between two training angles. |
| CV 11, full | 30° to 85° every 5° | Includes the most nearly edge-on view. Quick Fit uses this axis for a free CV inclination. |
| AGN 9, sparse | 10°, 55°, 85° | Same endpoints as the full AGN axis, with fewer intermediate views. |
| AGN 10, full | 10°, 25°, 40°, 55°, 70°, 85° | Quick Fit uses this axis for a free AGN inclination. |

An observer angle available in a raw file may lie outside the loaded emulator. For a CV at 85°, choose a model with the full inclination axis or one fixed at 85°. The fixed model cannot constrain the angle.

## Outputs

Expand **Grid loaded** for the measured wavelength range, pixel count, angles and lookup table size. **Run Files** counts table rows even if you downloaded only one run.

## Troubleshooting

If an angle is missing, check the `A…P…` column labels on the `Freq.` line of the first spectrum loaded. For missing parameter menus, check the lookup table and its `Run Number` column.

## References

[[Model Downloader]] · [[Training Tool]] · [[Developer Notes — Adding New Grids]]
