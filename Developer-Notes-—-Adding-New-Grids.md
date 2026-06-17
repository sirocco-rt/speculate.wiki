# Adding New Grids

A source-grounded checklist for introducing a new Sirocco grid to Speculate.

> ← Back to [[Developer Notes]]

---

## Overview

Speculate treats a grid as more than a directory of `.spec` files. A supported
grid needs a raw spectrum reader, shared metadata, parameter labels, inclination
column handling, lookup-table conversion rules, and enough downstream wiring for
the Training Tool, Quick Fit, Inference Tool, Benchmark Suite, and Grid
Inspector to agree about what the grid contains.

The central rule is to put grid-specific facts in
`Speculate_addons/grid_registry.py` first. The notebooks should ask the registry
for grid classes, labels, parameter tags, default values, and inclination
columns instead of duplicating one-off assumptions.

## Using the GridMaker agent

If working in VS Code with the project agents available, use the
`speculateGridMaker` agent to help with intake and implementation. Give it the
grid name, local/HuggingFace dataset state, parameter table, `.spec` layout,
lookup-table columns, templates, hosted model status, and desired workflow
scope. It should inspect the current AGN-style implementation, ask about any
scientific or file-layout facts it cannot verify, then follow the checklist
below. Do not let the agent guess physical conversions, run ordering, or `.pf`
template semantics.

## Before starting

Gather the facts that cannot be inferred safely from a filename:

| Question | Why it matters |
|----------|----------------|
| What is the training grid directory name? | This becomes the stable grid key used by selectors and filenames. |
| Is there a paired test grid? | Inference validation and Tier 2 benchmarks need a deterministic test-grid name. |
| Which `.spec` columns contain wavelength and flux? | Grid interfaces and fixed-inclination training must read the correct columns. |
| Which inclination angles are present? | Inclination selectors and trainable inclination axes need explicit mappings. |
| Which physical axes define `runN.spec`? | `get_flux()` must reproduce the grid's run ordering exactly. |
| What columns and units are in the lookup table? | Inference and Tier 2 benchmark truth must convert from physical rows into emulator-space labels. |
| Which axes are log-scaled in emulator space? | UI labels, diagnostics, lookup-table truth, and `.pf` export must use the same convention. |
| Which Sirocco `.pf` keys do fitted parameters map to? | Tier 3 export needs physical Sirocco parameter names, not display labels. |
| Are hosted pretrained models planned? | Model Downloader and Quick Fit need the right HuggingFace model repositories only when models exist. |
| Does the grid need a custom input SED or template post-processing? | AGN grids, for example, generate QSOSED `.dat` and `.ls` files during export. |

If any of these are uncertain, STOP and CHECK. Get an LLM to help (test)! Guessing here can produce spectra with the wrong physical interpretation.

## Files usually touched

| File | Grid-related responsibility |
|------|-----------------------------|
| `Speculate_addons/grid_registry.py` | Grid key, points, labels, log-axis flags, default parameters, inclination columns, test-grid names, lookup conversion, and emulator-to-physical conversion. |
| `Speculate_addons/Spec_gridinterfaces.py` | `GridInterface` subclass that reads `.spec` files and maps selected parameters to `runN.spec`. |
| `speculate_training.py` | Raw-grid processing, filename generation, inclination parameter handling, and trained-emulator discovery. |
| `speculate_quick_fit.py` | Local raw-grid processing, Quick Fit model metadata, fixed-inclination handling, and parameter labels. |
| `speculate_inference.py` | Emulator selection, validation test-grid discovery, inclination columns, and lookup-table truth labels. |
| `Speculate_addons/speculate_benchmark.py` | Tier 2 test-grid loading, ground-truth extraction, MCMC labels, and Tier 3 `.pf` export conversion. |
| `speculate_grid_inspector.py` | Local/hosted grid availability and raw-grid inspection behaviour. |
| `speculate_model_downloader.py` | Hosted raw-grid dataset discovery and extraction, when the grid is published on HuggingFace. |
| `Speculate_addons/hf_model_registry.py` | Pretrained emulator repositories, when curated models are published. |
| `exports/templates/*.pf` and `exports/templates/speculate_pf_exporter.py` | Sirocco template selection, physical post-processing, and any generated input spectra. |
| `speculate.wiki/` | User-facing grid notes and developer documentation. |


## Preparing hosted raw-grid datasets

Before uploading a new raw grid to the Sirocco HuggingFace Datasets
organisation, reduce the native Sirocco `.spec` files to the columns Speculate
actually reads and then compress the reduced files. This keeps hosted datasets
small while preserving the wavelength/flux columns needed by Training, Quick
Fit, Inference, Grid Inspector, and the Model Downloader.

The helper scripts live in `Speculate_addons/`:

| Script | Purpose | Default output |
|--------|---------|----------------|
| `lighten_spec_files.py` | Removes diagnostic columns such as `Created`, `Emitted`, `Disk`, `Wind`, and scattering counters when present. | A sibling `<grid>_reduced/` directory containing reduced `run*.spec` files. |
| `compress_grid.py` | Compresses reduced `.spec` files with LZMA/XZ, or decompresses hosted `.spec.xz` files for local use. | A sibling `<grid>_xz/` directory containing `run*.spec.xz` files. |
| `convert_logfile_to_parquet.py` | Converts `Grid_runs_logfile.txt` generated when using the `dynamic_grid.py` script (example in `Speculate_addons/dynamic_grid_example.py`) into the lookup table used by hosted previews, inference truth, and Tier 2 benchmarks. | `grid_run_lookup_table.parquet`. |

Typical preparation flow:

```bash
python lighten_spec_files.py reduce <raw_grid_dir>
python compress_grid.py compress <raw_grid_dir_reduced>
cd <raw_grid_dir_reduced_xz>
python convert_logfile_to_parquet.py
```

Upload the compressed `run*.spec.xz` files, not the uncompressed native Sirocco
outputs, together with `grid_run_lookup_table.parquet` from the raw grid
directory and any required auxiliary files or README metadata. The Model
Downloader expects hosted spectra to be available as `.spec.xz` archives and
decompresses them into local `sirocco_grids/<grid_name>/run*.spec` files.

Before publishing, spot-check at least one compressed file by decompressing it
and confirming that the registry `usecols` still point to the intended
wavelength and flux columns. Also verify that the lookup table's `Run Number`
values match the `runN.spec.xz` filenames exactly; downstream validation assumes
that mapping is deterministic.

## Implementation checklist

1. Add your lightened and compressed Sirocco spectra to the Sirocco organisation's HuggingFace Datasets, following the naming convention. The tools to aid in setting up a dataset are in `Speculate_addons/`.
2. Add (Download) the raw grid under `sirocco_grids/<grid_name>/` and confirm it contains
   `run*.spec` files plus `grid_run_lookup_table.parquet`.
3. Add or update the paired validation grid under `sirocco_grids/<test_grid_name>/`
   if inference validation or Tier 2 benchmarks should use it.
4. Add the grid entry to `Speculate_addons/grid_registry.py`. At minimum this
   should define `class_name`, `type`, `usecols`, `max_params`, any
   `quickfit_*` overrides, `default_params`, `file_param_ids`,
   `physical_param_ids`, points, labels, descriptions, benchmark map,
   log-scaled parameter IDs, `inclination_param_ids`, inclination columns,
   default fixed inclination, and test-grid name.
5. Add a `GridInterface` subclass in `Speculate_addons/Spec_gridinterfaces.py`.
   Its `get_flux()` method must reconstruct the correct `runN.spec` path from
   the selected emulator-space parameter values.
6. Use `os.path.join()` for spectrum paths and table-driven inclination lookup;
   avoid arithmetic such as `2 + (angle - 30) / 5` unless that is truly the
   grid's full inclination set.
7. Use `format_param_tag()` and `parse_param_tag()` from the registry for
   filenames. Speculate keeps the original concatenated digit tags for emulator
   compatibility; parameter IDs must be sorted in progressively increasing
   order, so tags such as `12391011` can be parsed as params 1, 2, 3, 9, 10,
   and 11.
8. Wire the grid through `get_grid_configs()` so Training and Quick Fit selectors
   see the same class, `usecols`, default parameters, and inclination choices.
9. Update inference and benchmark conversion paths so lookup-table rows and
   fitted emulator values convert through `lookup_row_to_emulator_values()` and
   `emulator_values_to_physical()`.
10. Add or update `.pf` template support if Tier 3 should export Sirocco input
   files. If the template contains repeated keys, such as multiple
   `Input_spectra.model_file` lines, verify every occurrence is updated.
11. Update Grid Inspector and downloader availability only when the raw dataset
    is actually present locally or published in the hosted dataset list.
12. Update wiki pages so users can identify the grid and developers can repeat
    the integration pattern.

## Defaults

For axes with three or more values, Speculate uses the middle grid value as the
default when that axis is fixed or omitted from a lower-dimensional emulator.
For axes with exactly two values, use the higher value, i.e. index `1`, because
there is no central grid point. This rule lives in `default_grid_value()` and is
used by the registry-backed grid interfaces and export conversion helpers.

Keep default policy close to the registry. A notebook-level fallback such as
`55` degrees is acceptable only after the grid-specific default has been queried
or when the grid is genuinely unknown.

## Validation

Run focused checks before handing the change to another reviewer:

| Check | What it catches |
|-------|-----------------|
| Compile touched Python files in the project environment | Syntax errors and missing imports introduced by the new registry/interface path. |
| Instantiate the new grid interface | Bad wavelength column, missing `run0.spec`, or broken skip-row handling. |
| Confirm `get_grid_configs()` exposes the grid | Missing class wiring or wrong Training/Quick Fit defaults. |
| Verify low and high grid corners | Run-order mistakes in `get_flux()`. |
| Cross-check lookup rows against `get_flux()` | Subtle parameter-order mistakes across the whole grid. |
| Load spectra at every supported inclination | Incorrect column mapping or stale CV-only inclination assumptions. |
| Convert lookup-table truth to emulator labels | Wrong log/linear convention or missing physical keys. |
| Convert emulator values back to Sirocco physical keys | Tier 3 export mistakes before a long MCMC run. |
| Export a temporary `.pf` when supported | Missing template keys, failed post-processing, or missing generated SED files. |
| Smoke-check an existing CV grid | Regressions in shared metadata or inclination helpers. |

Use the project virtual environment for runtime checks:

```bash
speculate/speculate_env/bin/python
```

The VS Code/Pylance snippet runner may use the system interpreter even after the
workspace environment is configured, so import failures there are not always
runtime failures.

## References

- `Speculate_addons/grid_registry.py` — shared grid metadata and conversion helpers.
- `Speculate_addons/Spec_gridinterfaces.py` — raw-grid reader classes.
- `exports/templates/speculate_pf_exporter.py` — `.pf` template selection and export post-processing.
- [[Grid Inspector — Available Grids]] — user-facing summary of currently supported grids.
