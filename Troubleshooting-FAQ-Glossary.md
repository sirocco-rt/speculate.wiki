# Troubleshooting, FAQ, and Glossary

Cross-cutting notes, frequently asked questions, and shared terminology that do not belong to a single tool page.

---

## How To Use This Page

This page is intentionally broad. Add a troubleshooting entry when an
issue surfaces in more than one workflow, an FAQ entry when the same
operational question recurs, and a glossary entry when a term appears
across multiple notebook pages.

## Troubleshooting

### Missing Tools In The App Sidebar

If the sidebar only exposes **Home**, **Grid Inspector**, and **Quick Fit**, you are in the hosted route set. Use a local install for Model Downloader, Training Tool, Inference Tool, and Benchmark Suite.

### No Local Grids Or Emulators Appear

- raw Sirocco grids belong under `sirocco_grids/`
- trained emulators and processed grids belong under `Grid-Emulator_Files/`

If those directories are empty, the corresponding dropdowns will also be empty.

### Observation File Cannot Be Uploaded Or Read

Use a CSV or TXT file with case-insensitive `WAVELENGTH` and `FLUX` headers, plus optional `ERROR`, or exactly two or three headerless columns in that order. The **Observation file format** accordion shows accepted layouts and provides downloadable examples.

Uploads are validated before saving, so a rejected upload does not replace an existing file. Malformed files already in `observation_files/` can still be selected and removed with **Delete Selected**. Bundled demos are protected.

### MCMC Produces Very Few Effective Samples

The most common fixes are:

- increase total steps
- tighten Stage 2 priors
- freeze weakly constrained nuisance parameters

### Export Buttons Are Missing

- In [[Quick Fit]], Stage 4 only appears after the Stage 3 fit finishes.
- In [[Inference Tool]], export is only enabled after MCMC has produced samples.

### Inference Is Slower Than Expected After Loading A Large Emulator

The first MLE/MCMC call decides between a fast cached path and a memory-efficient streamed path based on currently free VRAM. If the per-component Cholesky cache won't fit, the emulator streams blocks one component at a time — mathematically identical, but noticeably slower under MCMC.

- Free GPU memory by closing other notebooks or processes, then reload the emulator.
- Train a smaller emulator (fewer parameters, fewer PCA components, narrower wavelength range).
- Run on a GPU with more VRAM. The Training Tool's pre-training callout reports the expected inference-cache size for the current configuration so you can size the hardware in advance.

## FAQ

### What Is The Difference Between Quick Fit And The Inference Tool?

[[Quick Fit]] is the faster surrogate-based path for point estimates. [[Inference Tool]] is the GP-plus-MCMC path for deeper posterior analysis.

### Which Tools Work On HuggingFace?

The hosted deployment currently exposes only the lightweight routes: [[Home Tab]], [[Grid Inspector]], and [[Quick Fit]].

### Where Do Exported Files Go?

- Quick Fit exports currently go to `exports/`
- Inference exports default to `exports/`, but the output directory is editable in the export UI

### Do I Need Git LFS?

Git LFS is useful for the repository assets and a more complete local experience, but it is not required for the core Python environment itself.

## Glossary

### Grid Dataset

A named set of Sirocco spectra and metadata that defines the parameter space for training or inspection.

### Emulator

A surrogate model that predicts spectra from grid parameters faster than running Sirocco directly.

### Test Grid

A paired grid of held-out Sirocco spectra used for validation and benchmark workflows.

### PCA

Principal Component Analysis. In Speculate it reduces spectra to a smaller set of weights before surrogate modelling.

### GP

Gaussian Process. This is the surrogate model family used by the main Training Tool and Inference Tool workflow.

### MLE

Maximum Likelihood Estimation. In Speculate this is the optimiser stage used before MCMC.

### MCMC

Markov Chain Monte Carlo. In Speculate this is the posterior-sampling stage used by the Inference Tool.

### LOO

Leave-One-Out reconstruction or prediction, used heavily by Tier 1 benchmarks.

### EAS

Emulator Accuracy Score. A Tier 1 viewer convenience score built from PCA explained variance and LOO median RMSE.

### PPC

Posterior Predictive Check. In Tier 3 this measures how often the observed flux falls inside the posterior-predictive envelope.