# Training Tool

Train a PCA-plus-Gaussian-process emulator from a local Sirocco grid and save it for inference or benchmarking.

---

## Overview

The Training Tool turns a directory of raw Sirocco `.spec` files into a
spectral emulator that the [[Inference Tool]] and [[Benchmark Suite]]
can consume. It performs three stages in one notebook: it processes the
selected grid into a uniform `(parameters, wavelengths)` array, decomposes
each spectrum onto a low-dimensional PCA basis, and fits a Gaussian
process to the PCA weights as a function of the physical parameters. The
resulting `.npz` emulator file in `Grid-Emulator_Files/` records the PCA
basis, GP hyperparameters, kernel choice, training flags, and full loss
history.

Training is GPU-accelerated where a CUDA device is available; on CPU
small grids still complete in reasonable time, but full-resolution grids
become impractical. Continue-training mode exists so that an
emulator can be extended without recomputing the PCA basis.

## Availability

| Mode | Available |
|------|-----------|
| Local install | Yes |
| HuggingFace Space | No |

## Workflow

1. Select a local grid, the physical parameter axes that should become
  emulator inputs, and the inclination parameter treatment.
2. Choose preprocessing: wavelength range, flux scaling, optional Gaussian
   smoothing, and PCA component count.
3. (Optional) Run **Test PCA Reconstruction** to check explained variance
   before committing to GP training.
4. Pick the optimiser, kernel, and per-component / strict-weight options.
5. Train. The notebook streams the loss curve and writes the trained
   emulator to disk when training completes.

## Data Preparation Controls

| Control | Effect |
|---------|--------|
| **Grid selector** | Chooses the local dataset folder under `sirocco_grids/`; the inline info accordion points to [[Grid Inspector — Available Grids]] for the maintained grid catalogue |
| **Parameter multiselect** | Picks which non-inclination grid axes become emulator inputs |
| **Inclination parameter** | Chooses one inclination treatment: a fixed observer angle or one trainable inclination axis such as sparse, mid, or full where the selected grid supports it |
| **Min / Max Wavelength** | Restricts the spectrum before grid processing and PCA |
| **Flux Scale** | `linear`, `log`, or `continuum-normalised` preprocessing |
| **Smooth Spectra (Gaussian σ = 2)** | Applies a Gaussian smoothing pass with `σ = 2` pixels before PCA |
| **PCA Components** | Sets the retained PCA dimension |
| **Test PCA Reconstruction** | Builds the processed grid (if needed) and runs `Emulator.test_pca(...)` for diagnostics |

## GP Training Controls

| Control | Default | Effect |
|---------|---------|--------|
| **Optimisation Method** | `Nelder-Mead` | Choose `Nelder-Mead`, `L-BFGS-B`, or `CMA-ES` |
| **Max Iterations** | 10000 | Optimiser iteration cap |
| **GP Kernel** | RBF (or saved kernel when continuing) | Choose `rbf`, `matern52`, or `matern32` |
| **Strict Weight Fit** | off | Treats PCA weights as direct observations by removing the `iPhiPhi / lambda_xi` regularisation term; numerical jitter remains |
| **Per-Component Training** | on | Optimises each PCA component independently using the block-diagonal covariance path |
| **Refine λ_ξ after training** | on | Runs a 1-D bounded refinement of `lambda_xi` after per-component training (non-strict mode only) |
| **Continue Training** | off | Reloads an existing emulator and extends training instead of starting fresh |

## Behind The Scenes

- The processed grid is written first as a configuration-specific
  `_grid_*.npz` file. PCA and GP training read from that file rather than
  re-processing the raw spectra each time.
- Physical parameters and the inclination parameter control are merged before
  filenames and training grids are built. If the inclination parameter is
  trainable, its parameter ID is included in the legacy concatenated parameter
  tag. If a fixed observer angle is selected, that angle is encoded separately
  as the `_<angle>inc` filename suffix.
- `Emulator.from_grid(...)` performs PCA on the processed grid and
  constructs the GP training problem with `block_diagonal=True`, which is
  the path used for per-component training.
- For per-component training, each PCA component is optimised
  independently and `lambda_xi` is refined afterward when strict-weight
  mode is off.
- When a block-diagonal V₁₁ would exceed available GPU memory, the
  backend falls back to a memory-efficient path that builds blocks on
  the fly.
- The pre-training callout estimates two memory footprints against the
  currently free VRAM: peak training usage and the peak of the
  reusable per-component Cholesky cache that the inference path tries
  to build on first call. When that cache won't fit, inference falls
  back to per-component streaming — mathematically identical, but
  noticeably slower under MCMC. The callout uses **STOP** headings when
  either footprint is expected to OOM and a **Warning** heading when
  memory will be tight.
- The grid dropdown defaults to `speculate_cv_no-bl_grid_v87f` when it
  is present under `sirocco_grids/`; otherwise the first available grid
  is selected.

In the per-component path the minimized GP objective is the summed negative
log-likelihood of the PCA weights, up to the additive Gaussian normalization
constant omitted by the implementation,

$$
\mathcal{L}_{\mathrm{NLL}} = \sum_k \frac{1}{2}\left(\log \det V_{11,k} + w_k^\top V_{11,k}^{-1} w_k\right),
$$

where each $V_{11,k}$ combines the kernel matrix, optional `iPhiPhi / λ_ξ`
regularisation, and variance-scaled jitter. Strict-weight mode removes
the `λ_ξ` term.

For a single PCA component in the non-strict block-diagonal path, the matrix
used in that objective is

$$
V_{11,k} = K_k(X, X) + \left(\frac{d_k}{\lambda_\xi} + \epsilon_k\right)I,
$$

where $K_k(X, X)$ is the GP kernel matrix for component $k$,
$d_k = [ (\Phi\Phi^\top)^{-1} ]_{kk}$ is the component's diagonal PCA-basis
term, and $\epsilon_k$ is the small variance-scaled jitter used for numerical
stability. In strict-weight mode this becomes

$$
V_{11,k}^{\mathrm{strict}} = K_k(X, X) + \epsilon_k I,
$$

so `lambda_xi` is not part of the fitted covariance in that mode.

The live loss curve and saved `loss_history` use optimizer evaluations. In
joint training these are total negative log-likelihood values; in
per-component training they are component-local objective values because each
PCA-weight GP is optimized separately. Smaller values are better within the
quantity being optimized. When the final emulator summary can use a
materialized `V11`, it reports the final total NLL for the complete emulator.
The reported log-likelihood is the same total objective with the opposite sign,
so it will often appear as a large negative number.

When continuing training from an existing emulator, the current
per-component and strict-weight controls in the notebook override the training
flags saved in the NPZ. The saved kernel still takes precedence over the kernel
dropdown, because changing kernels requires rebuilding the emulator state.

## Outputs

- A processed grid file in `Grid-Emulator_Files/` keyed to the exact
  parameter list, wavelength range, scale, and smoothing settings.
- A trained emulator NPZ in `Grid-Emulator_Files/` containing the PCA
  basis, GP hyperparameters, kernel type, training flags, explained
  variance, and `loss_history`.
- A processing log at `logs/grid_processing.log`.
- Live notebook output: status, log lines, and the loss-vs-iteration
  chart.

## Troubleshooting

- **No grid appears.** Populate `sirocco_grids/` first via
  [[Model Downloader]].
- **PCA test refuses to run.** The grid selector, parameter multiselect, and
  inclination parameter dropdown must all be set.
- **Training is slow.** Reduce wavelength range, lower the PCA component
  count, or enable a GPU.
- **An emulator already exists for this configuration.** Use **Continue
  Training** instead of starting from scratch if you want to extend it.
- **Kernel mismatch warning while continuing.** The saved emulator's
  kernel takes precedence; the dropdown is informational in that case.

## References

- `speculate_training.py` — full marimo notebook driving the tool.
- `Starfish/emulator/emulator.py` — `Emulator.from_grid`, `train`, and
  `test_pca` implementations.
- [[Inference Tool]] — first-class consumer of the trained emulator.
- [[Benchmark Suite]] — emulator-quality reports.

