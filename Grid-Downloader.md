# Grid Downloader

Download published Sirocco spectral grids from HuggingFace and unpack them into Speculate's local working directories.

---

## Overview

Sirocco grids are too large to ship inside the Speculate repository, so they
are published as separate datasets under the
[Sirocco-rt](https://huggingface.co/Sirocco-rt) HuggingFace organisation.
The Grid Downloader is the supported way to bring those datasets onto your
local machine. It discovers every dataset whose name contains `grid`, lets
you preview the parameter-lookup table for individual runs, and decompresses
the LZMA-encoded `.spec.xz` archives into `sirocco_grids/<dataset>/` where
the rest of the Speculate suite expects to find them.

The tool is local-only. Use it before opening [[Grid Inspector]], building a
training set in the [[Training Tool]], or running any local validation that
expects raw `.spec` files on disk.

## Availability

| Mode | Available |
|------|-----------|
| Local install | Yes |
| HuggingFace Space | No (locked in the sidebar) |

The hosted Space already runs from a published dataset and does not need
the downloader.

## Workflow

1. **Pick a dataset** from the dropdown of `Sirocco-rt/*grid*` repositories.
2. **Choose the scope** — the entire dataset, or one specific
   `runNNN.spec.xz` archive.
3. **Preview the lookup table** (optional) to confirm the physical
   parameters of the selected run before committing to a download.
4. **Run an action**:
   - **Download & Decompress** — the standard path; downloads archives,
     stages auxiliary files, and writes extracted `.spec` files.
   - **Download Only** — populates the HuggingFace cache without unpacking.
   - **Decompress Downloaded Files** — expands archives that are already
     in the cache.

## Controls

| Control | Effect |
|---------|--------|
| **Select a dataset** | Chooses one dataset under `Sirocco-rt` whose name contains `grid` |
| **What would you like to download?** | Toggles between full-dataset and single-run mode |
| **Select file** | Picks a `runNNN.spec.xz` archive in single-run mode |
| **Lookup table preview** | Reads `grid_run_lookup_table.parquet` over HTTP and shows the parameter row for the selected run |
| **Download & Decompress** | End-to-end download and extraction into `sirocco_grids/<dataset>/` |
| **Download Only** | Downloads archives into the HuggingFace cache; no extraction |
| **Decompress Downloaded Files** | Extracts archives that are already cached locally |

## Behind The Scenes

- The dataset list comes from a HuggingFace API query for datasets owned by
  `Sirocco-rt` whose names contain `grid`. Files are filtered to entries
  matching `run*.spec.xz` for the spectra and a small allow-list for
  metadata. Spectra are sorted by integer run number.
- Lookup previews download `grid_run_lookup_table.parquet` directly over
  HTTPS and decode it with `pandas`, so a missing or renamed lookup file
  is non-fatal — the rest of the download continues to work.
- Archives are decompressed with the standard library's `lzma` module.
  The compressed `.spec.xz` files remain in the HuggingFace cache so a
  retried decompression does not re-download.

## Outputs

- `sirocco_grids/<dataset>/runNNN.spec` — decompressed spectra.
- `sirocco_grids/<dataset>/<auxiliary files>` — anything bundled with the
  dataset that is not a per-run archive (e.g. lookup tables, README files).
- HuggingFace cache (`~/.cache/huggingface/`) — original `.spec.xz`
  archives, retained for re-extraction.

## Troubleshooting

- **No datasets appear.** The HuggingFace API query failed or returned
  nothing. Check connectivity and that the `Sirocco-rt` organisation is
  reachable; private datasets require authentication via
  `huggingface-cli login`.
- **Lookup preview fails but download still works.** The dataset is
  missing `grid_run_lookup_table.parquet` or the parquet HTTP fetch
  failed. Downloads do not depend on the preview.
- **Archives downloaded but no `.spec` files visible.** You used
  *Download Only*. Re-run with *Download & Decompress* or use the
  *Decompress Downloaded Files* action.
- **A single run fails to extract.** The archive is likely truncated.
  Re-download just that run; the cache will be replaced.

## References

- `speculate_grid_downloader.py` — full marimo notebook driving the tool.
- [Sirocco-rt on HuggingFace](https://huggingface.co/Sirocco-rt) — published datasets.
- [[Grid Inspector]] — next step after a successful download.

