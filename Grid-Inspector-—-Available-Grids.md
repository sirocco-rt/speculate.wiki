# Available Grids

A short guide to the grid datasets currently supported by the Grid Inspector.

> ← Back to [[Grid Inspector]]

---

## Overview

The Grid Inspector reads the selected grid's lookup table and `.spec` headers to
build its run selector, parameter dropdowns, wavelength range, and inclination
choices. Local installs discover any extracted grid directory under
`sirocco_grids/`; the hosted HuggingFace Space builds its dataset list from the
shared grid registry, including each production grid and its paired test grid.

Speculate currently recognises three production grid families in its shared grid
registry: two CV disk-wind grids and one AGN grid. The table below uses the
local grid directories and registry keys used by the rest of the application.

## Grid summary

| Grid | Registry key | Training spectra | Test grid | Inclinations |
|------|--------------|------------------|-----------|--------------|
| CV with boundary layer | `speculate_cv_bl_grid_v87f` | 6561 | `speculate_cv_bl_testgrid_v87f` | 30-85 degrees in 5-degree steps |
| CV without boundary layer | `speculate_cv_no-bl_grid_v87f` | 729 | `speculate_cv_no-bl_testgrid_v87f` | 30-85 degrees in 5-degree steps |
| AGN v1.3 | `speculate_agn_grid_v1.3` | 1944 | `speculate_agn_testgrid_v1.3` | 10, 25, 40, 55, 70, and 85 degrees |

The training-spectra counts reflect the local grids currently staged under
`sirocco_grids/`. The hosted deployment exposes all six published datasets in
the registry: three production grids and their three paired test grids.

## CV with boundary layer

The CV BL grid models a cataclysmic-variable disk-wind setup with boundary-layer
emission included as part of the grid. Its file-defining physical axes are:

| Parameter ID | Label |
|--------------|-------|
| `param1` | `Disk.mdot` |
| `param2` | `Wind.mdot` |
| `param3` | `KWD.d` |
| `param4` | `KWD.mdot_r_exponent` |
| `param5` | `KWD.acceleration_length` |
| `param6` | `KWD.acceleration_exponent` |
| `param7` | `Boundary_layer.luminosity` |
| `param8` | `Boundary_layer.temp` |

It exposes three inclination axes for training: sparse (`param9`), mid
(`param10`), and full (`param11`). The raw `.spec` files contain the full
30-85 degree column set at 5-degree spacing.

## CV without boundary layer

The CV no-BL grid uses the same disk-wind parameterisation as the CV BL grid but
omits the boundary-layer luminosity and temperature axes. Its file-defining
physical axes are `param1` through `param6`, with the same sparse, mid, and full
inclination-axis options as the BL grid.

Use this grid when you want the CV wind model without varying boundary-layer
emission as part of the emulator parameter space.

## AGN v1.3

The AGN grid models an AGN disk-wind setup with eight file-defining physical
axes and two inclination-axis options. The emulator-space axes stored in the
registry are scaled values, so the labels describe ratios or transformed units
where appropriate:

| Parameter ID | Label |
|--------------|-------|
| `param1` | `Central_object.mass` |
| `param2` | `Disk.mdot / Mdot_Edd` |
| `param3` | `Wind.mdot / Disk.mdot` |
| `param4` | `Wind.filling_factor` |
| `param5` | `KWD.d` |
| `param6` | `KWD.mdot_r_exponent` |
| `param7` | `KWD.acceleration_length / R_g` |
| `param8` | `KWD.acceleration_exponent` |

The sparse inclination axis (`param9`) contains 10, 55, and 85 degrees. The full
inclination axis (`param10`) contains 10, 25, 40, 55, 70, and 85 degrees, matching
the raw `.spec` flux columns.

## Availability notes

| Mode | Behaviour |
|------|-----------|
| Local install | The Grid Inspector lists any extracted directory under `sirocco_grids/`, including the AGN grid when it is present locally. |
| HuggingFace Space | The Grid Inspector lists every registry-backed production and test-grid dataset, then streams the selected lookup table and spectra from `Sirocco-rt/<dataset>`. |
| Model Downloader | Raw grid dataset discovery is generic: it queries Sirocco-rt HuggingFace datasets whose names contain `grid`. |
| Pretrained emulators | Pretrained emulator discovery checks `Sirocco-rt/speculate_cv_emulators` and `Sirocco-rt/speculate_agn_emulators`.

## Behind the scenes

The Grid Inspector uses the shared registry only to discover the hosted
production/test dataset names. It builds each plot generically by reading the
lookup table columns for parameter controls and extracting inclination angles
from the `.spec` header.

For AGN Tier 3 exports, fitted emulator values are converted back to physical
Sirocco keys and the `.pf` exporter generates a QSOSED `.dat` plus `.ls` input
SED before updating the AGN template.

## Troubleshooting

| Symptom | Likely cause | Action |
|---------|--------------|--------|
| The AGN grid does not appear locally | The directory is not present under `sirocco_grids/` | Download or copy `speculate_agn_grid_v1.3` into `sirocco_grids/`. |
| A hosted production or test grid is absent | The dataset is not represented by a production-grid registry entry and `test_grid_name` | Add or correct the shared registry entry after publishing the dataset. |
| Inclination options look wrong | The `.spec` header does not expose the expected `A...` columns | Inspect `run0.spec` and verify the header matches the grid design. |
| Parameter dropdowns are missing | The lookup table is missing or unreadable | Restore `grid_run_lookup_table.parquet` or re-run the downloader. |

## References

- `speculate_grid_inspector.py` — Grid Inspector notebook and local/hosted grid selection.
- `Speculate_addons/grid_registry.py` — grid keys, labels, defaults, inclinations, and conversion helpers.
- [[Developer Notes — Adding New Grids]] — implementation checklist for future grids.