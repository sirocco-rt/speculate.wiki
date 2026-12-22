# Adding New Grids

Prepare Sirocco spectra and check that each parameter combination selects the intended run and viewing angle.

> ← Back to [[Developer Notes]]

---

## Overview

Match one row of the simulation log to a file, an observer column and a set of emulator inputs. Then work back to the original physical quantities. Keep the native header and parameter file to hand. A column labelled `Wind.mdot` can contain a rate or a fraction.

## Availability

| Mode | What becomes available |
| --- | --- |
| Local install | Grid Inspector lists local directories. Training and Quick Fit require a registered production grid and reader. |
| HuggingFace Space | Grid Inspector lists registered production and test datasets. Quick Fit loads published models from the configured model repositories. |

## Workflow

Changing the band, smoothing or PCA count only requires retraining. A new physical axis or a missing observer column requires additional spectra. Check [[Grid Inspector — Available Grids]] first.

1. Record the production and test names, run order, parameter values and units. Check the `Freq.` header, wavelength direction and every observer column. Keep `run0.spec` for the existing training readers.
2. Prepare the spectra and lookup table below. Match **Run Number** to the unpadded integer in each `run<number>.spec` filename.
3. Register the reader, physical axes, inclination choices, defaults and conversion rules. Check that the new grid appears in Training and Quick Fit.
4. Compare the first, middle and last combinations and every supported angle with the original spectra. Check a test-grid truth row and export a trial `.pf` before running an observational benchmark.
5. Update [[Grid Inspector — Available Grids]] with the verified dataset names and viewing angles. Record any unavailable workflows.

### Check the mapping between files and parameters

Select a run with different indices on adjacent axes. A central point with identical indices can hide an error in axis order. Repeat the check at the grid boundaries.

| Where to look | What to check |
| --- | --- |
| Lookup table and `.spec` header | The run number identifies the correct file and its physical inputs. |
| Emulator inputs | Ratios, logarithms and units match the coordinates in the grid registry. |
| Observer column | Changing the viewing angle selects the matching flux column in the same file. |
| Exported `.pf` | The original physical inputs and the chosen observer are recovered. |

### Prepare the files

From the Speculate root, set `raw` to the directory containing the original spectra and `Grid_runs_logfile.txt`. Replace the example path before running these commands.

```bash
raw=/path/to/grid
python Speculate_addons/lighten_spec_files.py reduce "$raw"
python Speculate_addons/compress_grid.py compress "${raw}_reduced"
converter="$PWD/Speculate_addons/convert_logfile_to_parquet.py"
(cd "$raw" && python "$converter")
```

A native Sirocco spectrum can have columns such as `Created` and `Emitted` between `Lambda` and the observer spectra. The reduction removes the diagnostic columns it recognises. Read the new header before using column numbers from another grid. For the existing readers the first two columns must be frequency and wavelength, followed by the observer columns. The converter reads a comma-separated log in the current directory. If **Run Number** is missing, it uses the zero-based row index. Verify this ordering against the simulation files.

## Controls

### Register the grid

These three entries from `speculate_cv_no-bl_grid_v87f` distinguish the six axes that select a run file from the axis that selects a viewing angle.

```python
{
    "default_params": [1, 2, 3, 4, 5, 6, 9],
    "quickfit_default_params": [1, 2, 3, 4, 5, 6, 11],
    "file_param_ids": [1, 2, 3, 4, 5, 6],
}
```

Both tools read the same runs. Axis 9 selects three angles for GP training. Axis 11 selects twelve for Quick Fit.

| Setting | What to specify or verify |
| --- | --- |
| `Speculate_addons/grid_registry.py` | Production key, paired `test_grid_name`, family, reader class, `usecols`, points, labels, descriptions, physical and file-defining axes, logarithmic axes, inclination columns and benchmark labels |
| Training and Quick Fit | Set allowed and default parameter IDs, including any `quickfit_*` overrides. Include the reader in `get_grid_configs()`. |
| `Speculate_addons/Spec_gridinterfaces.py` | Match the file order to the original parameter combinations. For the existing grids the final physical axis varies fastest. Inclination selects a flux column. |
| Fixed axes | Omitted axes use index $\lfloor n/2\rfloor$ for $n$ values. A two-point axis therefore uses the higher entry. Set the fixed inclination to a valid raw angle. |
| Model filenames | Use increasing parameter IDs. Check that `format_param_tag` and `parse_param_tag` round-trip the selection, including two-digit IDs. |
| Test and export coordinates | Verify `lookup_row_to_emulator_values` and `emulator_values_to_physical` against physical inputs. Check the template and repeated keys in `exports/templates/`. |

### What needs a separate conversion?

For an AGN, an acceleration length in gravitational radii depends on the mass of the central object. A value in centimetres in the simulation log has to be divided by $R_g=GM/c^2$ before the logarithm is taken. In the other direction the exporter uses the fitted mass to recover the length in centimetres. Check at two different masses. A conversion using a fixed radius could pass a single test.

### Boundary-layer coordinates

The CV lookup table records luminosity $L_{\rm BL}$ and temperature $T_{\rm BL}$. Speculate 0.6.0 passes these straight to the emulator. To check the fractions by hand, use the run's disc accretion rate and the white dwarf parameters in `exports/templates/speculate_cv_bl_v87f_template.pf`. The template gives `Central_object.mass(msol)` = 0.8 and `Central_object.radius(cm)` = $7.25182\times10^8$. Convert the mass to grams and the accretion rate to g s⁻¹.

- **Axis 7** is $L_{\rm BL}/L_{\rm disc}$, where $L_{\rm disc}=GM_{\rm WD}\dot M_{\rm disc}/(2R_{\rm WD})$.
- **Axis 8** is $H/R_{\rm WD}=L_{\rm BL}/(4\pi R_{\rm WD}^2\sigma T_{\rm BL}^4)$. When luminosity and temperature are both zero, every height gives the same result. Use the original grid coordinates for the height.

Use the unrounded values for a round trip through the exporter. Check that the original luminosity and temperature are recovered at the same accretion rate.

## Outputs

- The commands create sibling directories `<grid>_reduced/` and `<grid>_reduced_xz/`, and write `grid_run_lookup_table.parquet` in the original log directory.
- For local training use `sirocco_grids/<grid>/run<number>.spec`. For a hosted dataset include the compressed `run<number>.spec.xz` files and the lookup table. The downloader searches Sirocco-rt datasets containing `grid` in their names.
- The benchmark viewer looks for a test directory by replacing `_grid_` with `_testgrid_`. Check that this agrees with the registered name. For AGN exports, check the generated QSOSED `.dat` and `.ls` files as well as the template.

## Troubleshooting

A listed directory alone does not establish that a grid is trainable. Check the registered name, `run0.spec`, angle mapping and file order. Use separate output directories when preparing new data. The reduction and compression tools can replace existing files. After correcting spectra, rebuild any affected processed grids and models before repeating validation.

## References

[Sirocco spectrum files](https://sirocco-rt.readthedocs.io/en/latest/output/spectrum_files.html) · [Grid preparation and validation checklist](https://github.com/sirocco-rt/speculate/blob/main/.github/agents/speculateGridMaker.agent.md) · [[Model Downloader]] · [[Training Tool]] · [[Benchmark Suite]]
