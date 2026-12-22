# Training Tool

Train a Gaussian-process (GP) emulator of the principal component weights of a local Sirocco grid.

---

## Overview

The depth and width of a spectral line often change together across a grid. Principal component analysis (PCA) describes these changes with a set of spectral patterns, or *eigenspectra*. Add them in different proportions to the mean spectrum to reconstruct each training spectrum.

The GP predicts the weight of each pattern between simulations. If a line is poorly reproduced, first check whether the retained patterns can describe it. Then check how well the GP predicts their weights in [[Benchmark Suite — Tier 1 Grid Reconstruction]].

## Availability

| Mode | Access |
| --- | --- |
| Local install | Open `/training`. CPU paths are available. CUDA enables GPU acceleration and the GPU diagnostics. |
| HuggingFace Space | Locked in the sidebar. Use [[Quick Fit]] with a pre-trained model. |

## Workflow

1. Use [[Model Downloader]] to extract the production grid. **Select Grid** prefers `speculate_cv_no-bl_grid_v87f` when available, otherwise the first listed grid.
2. Under **Select parameters to include**, choose the physical axes to vary. All start selected. Omitted three-point axes use the middle value and two-point axes use the higher value.
3. **Inclination parameter** starts on the sparse set of three angles (axis 9). Choose another sampling or one fixed angle. See [[Grid Inspector — Available Grids]] for the angles.
4. Set the spectral range and scale. Run **Test PCA Reconstruction** to check the fraction of variance explained by the selected components.
5. Check the training and inference memory estimates. Click **Train Emulator** for a new model. **Before reusing a filename**, copy the existing model elsewhere. Both **Re-train** and **Continue Training** write to the same file.

### Choose the training set

- **Keep an axis** if you want to infer it or fix it to a target-specific value later. Omitting it commits every prediction to the grid default. Check the bold values in [[Grid Inspector — Available Grids]].
- **Choose inclination by coverage.** The sparse and intermediate CV choices stop at 80°. The full CV set reaches 85°. If you train at a single angle, only that angle is available to the fit.
- **Allow for the fit window.** Both fitting tools trim 10 Å from each end. Leave space for the lines and the continuum on either side.
- **Check smoothing.** Smoothing can raise the explained variance while broadening a sharp line. Compare component counts at the same smoothing, scale and interval.

## Controls

| Control | New model default | Choices or effect |
| --- | --- | --- |
| **Min Wavelength (Å)** and **Max Wavelength (Å)** | 850 and 1850 | 800–8000 Å in 1 Å steps |
| **Flux Scale** | linear | linear, log or continuum-normalised |
| **Smooth Spectra** | Off | Gaussian smoothing with σ = 2 pixels before the flux transform |
| **PCA Components** | 10 | 2–30 |
| **Optimisation Method** | Nelder-Mead | Also L-BFGS-B and CMA-ES |
| **Max Iterations** | 10,000 | 100–100,000 in steps of 100. The budget applies to each component in separate fits. CMA-ES counts evaluations. Nelder-Mead uses a preliminary run of up to 50 iterations per component before the main fit. |
| **GP Kernel** | RBF (Squared Exponential) | Also Matérn-5/2 and Matérn-3/2 |
| **Strict Weight Fit** | Off | Removes the PCA truncation term but keeps numerical jitter. |
| **Per-Component Training** | On | Fits the weights of each component independently. Switch off for a joint fit. |
| **Refine λ_ξ after training** | On | Refines the shared truncation term after separate fits with strict fitting off. |

### Which flux scale should I train on?

| **Flux Scale** | What the model learns |
| --- | --- |
| **linear** | Flux density, including the absolute level and continuum slope. Use this scale if you need to retain the sign of a flux. |
| **log** | Base-10 log flux. Equal flux ratios give equal differences on this scale. The grid reader replaces non-positive fluxes with 10⁻³⁰ before taking the logarithm. |
| **continuum-normalised** | Line profiles relative to a smooth continuum fitted over the training band. The original flux level and continuum slope cannot be recovered from the divided profiles. |

For a continuum-normalised model, inspect broad features over the intended band in [[Grid Inspector]]. Changing the band changes which wavelengths determine the continuum. The grid reader fits a quadratic in $\log_{10}\lambda$ to $\log_{10}F$ with 3σ clipping for up to five iterations.

### How many components do I need?

Click **Test PCA Reconstruction** to see how much variation across the training spectra the selected components retain. Keep the grid axes, smoothing, flux scale and wavelength limits fixed when comparing component counts.

Explained variance summarises the entire band. A narrow feature can carry little of that variance and still determine the velocity you want to measure. After training, use [[Tier 1|Benchmark-Suite-—-Tier-1-Grid-Reconstruction]] to inspect the same wavelengths in independent spectra.

- If the **PCA-only** reconstruction loses structure there, try more components and check again.
- If the **PCA-only** reconstruction preserves the feature but the **model** prediction does not, investigate how the GP predicts the weights.

Use the smallest count that preserves the features you need at the required accuracy.

### Choose the GP settings

**GP Kernel** sets how the PCA weights vary between grid points. RBF assumes the smoothest variation. Matérn-5/2 allows sharper changes and Matérn-3/2 allows sharper changes still. If the difference matters for a line, compare the same independent test spectra with each kernel. Inference uses a separate Matérn-3/2 kernel for correlations between wavelengths.

### Per-Component Training and Strict Weight Fit

With **Per-Component Training** on, each fit varies one variance and one length scale per input axis. With three axes and ten components, that means ten fits of four parameters each. Switch it off to fit the components together.

Start with **Strict Weight Fit** off so the GP allows for truncating the PCA basis. To test the effect of removing this allowance, compare the standardised leave-one-out residuals and independent spectral errors in Tier 1 with the switch on and off. Look for residuals wider than the predicted errors.

### Optimisation Method

**Nelder-Mead** searches without gradients. **L-BFGS-B** uses local gradient estimates and bounds. **CMA-ES** evaluates a population of candidates, which costs extra evaluations but explores alternatives to a single local search.

### Keep or replace a model

**Load Existing Emulator** restores the settings encoded in the filename and reads the saved kernel.

| Purpose | Action | What happens to the file |
| --- | --- | --- |
| Inspect the weights of an existing emulator | **Load** | Builds the diagnostics without starting an optimisation. |
| Give the current solution more time | **Continue Training** | Starts with the saved parameters and kernel, applies the current strict and per-component settings and saves back to the same path. |
| Compare kernels | Select a different kernel and **Re-train** | Starts afresh. The filename omits the kernel and optimiser. |

For a kernel comparison, keep each version in a separate folder outside `Grid-Emulator_Files/`. Restore one at a time under its original name alongside the matching processed grid. For [[Benchmark Suite — Tier 1 Grid Reconstruction]], match the `_emu_` file to its `_grid_` file by the axes, flux scale, smoothing, viewing angle and wavelength band.

## Outputs

The notebook reuses a matching processed grid or creates one. Both filenames encode the grid, sorted parameter IDs, scale, optional `_smooth`, optional `_<angle>inc` and wavelength limits. The emulator adds the PCA count. Grid processing logs to `logs/grid_processing.log`.

The emulator file stores the PCA basis, band means, GP kernel and fitted parameters, training flags and, when available, the explained variance and loss history.

### What does normalisation before PCA preserve?

Continuum division uses a different value at each wavelength. PCA preparation removes **one number per spectrum**. The emulator estimates that number again when predicting a spectrum.

Let $f_j$ be the flux on the chosen scale in bin $j$, and $m=N^{-1}\sum_{j=1}^{N}f_j$ the mean over the $N$ bins. If $g$ is the reconstructed profile and $\widehat m$ the predicted band mean, the two steps are

| Training scale | Before pixel standardisation | Restored prediction |
| --- | --- | --- |
| Linear or continuum-normalised | $f/m$ (use 1 as the divisor if $m=0$) | $g\,\widehat m$ |
| Log | $f-m$ in log flux | $g+\widehat m$ in log flux |

In **0.6.0**, a regular grid uses linear interpolation along each parameter axis. For non-log models with positive means throughout, the emulator interpolates $\log_{10}m$ and converts back to a multiplier. A log model interpolates the additive offset directly.

For a continuum-divided spectrum this restores the mean of the **divided profile**. For a linear spectrum it restores the brightness scale. If the line shape agrees but the flux level differs, check the band mean separately from the shape errors in [[Benchmark Suite — Tier 1 Grid Reconstruction]].

### Why can the loss jump during training?

With **Per-Component Training** selected, a new optimisation starts for each component. A jump can simply mark the change from one set of weights to the next. Compare the loss during the fit of a single component before deciding whether to allow more iterations.

For weights $w_k$ the contribution to the negative log likelihood, apart from a constant, is

$$
L_k=\tfrac12\left(\ln\det V_k+w_k^\mathsf{T} V_k^{-1}w_k\right),\qquad
V_k=K_k+\left(d_k/\lambda_\xi+\epsilon_k\right)I.
$$

Here $K_k$ is the kernel matrix, $d_k$ is the corresponding diagonal entry of the inverse Gram matrix of the PCA basis, and $\epsilon_k$ is numerical jitter. Strict fitting drops $d_k/\lambda_\xi$. **Final Total NLL** covers the whole model. If unavailable, the summary shows **Best Recorded Loss**, which can refer to just one component.

For GP diagnostics, **Varying Parameter (X-axis)** starts on the first axis and **Fixed Grid Position** on the lowest index. **From Component** and **To Component** initially span component 0 to component 5 or the last available component, whichever comes first. Compare the blue grid weights with the orange prediction and its ±2σ band. Moving **Fixed Grid Position** changes the other coordinates together.

## Troubleshooting

A folder containing only `.spec.xz` files can appear in the selector. Extract the `.spec` files before training. Check **Est. Training Usage** and **Inference cache estimate** separately. The full covariance storage grows with the number of components and the square of the number of training spectra. For a CV, going from three to twelve inclinations multiplies the spectrum count by four and this storage estimate by sixteen, with the other axes unchanged.

If a single component exceeds free memory, reduce the number of grid points or free GPU memory. Reducing the PCA count alone leaves that block size unchanged. If only the cache estimate is too large, inference can stream one component at a time but repeated likelihood evaluations may take longer.

## References

[[Quick Fit — Stage 2 Model Training]] · [[Inference Tool]] · [[Benchmark Suite]]
