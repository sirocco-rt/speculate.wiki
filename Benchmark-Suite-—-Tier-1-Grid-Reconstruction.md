# Benchmark Suite — Tier 1 Grid Reconstruction

Measure how much spectral structure is lost in PCA and how much error the GP adds.

> ← Back to [[Benchmark Suite]]

---

## Overview

**Leave-one-out prediction (LOO)** withholds one training spectrum's weights at a time. The Gaussian process predicts them from the others, using the existing PCA basis and fitted GP parameters.

**Independent reconstruction** uses separate Sirocco runs. The GP predicts each spectrum from the inputs in the test grid's lookup table. No parameters are adjusted to improve the match.

## Availability

| Mode | Access |
| --- | --- |
| Local install | Requires the matching processed grid. A local test grid enables independent reconstruction. |
| HuggingFace Space | The Benchmark Suite is locked. |

## Workflow

1. Select the GP **Emulator** and **Tier 1**. Check **Grid (Tier 1)**. The matching `_grid_` file in `Grid-Emulator_Files/` has the same preprocessing settings as the emulator, without the PCA count.
2. For the independent check, confirm **Test Grid (Tier 1 RMSE / Tier 2)**. The paired directory needs `grid_run_lookup_table.parquet` and local `run<number>.spec` or `.spec.xz` files.
3. If the model includes [[CV boundary-layer axis 7 or 8|Grid-Inspector-—-Available-Grids]], use the training-grid PCA and LOO checks in 0.6.0. All 50 published test runs supply values outside the GP input range, so neither independent RMSE curve is available.
4. Click **Run Benchmark**. Compare the PCA-only and GP curves where the lines of interest lie. A trainable inclination uses every raw angle inside the trained limits. A fixed-angle model uses its own angle.

## Controls

In the live reconstruction explorer, **Grid point index** starts at 0. Compare the original, PCA and leave-one-out (LOO) spectra and the propagated ±2σ band. **Add mean spectrum to individual components** starts off.

## Outputs

| Measure | Interpretation |
| --- | --- |
| PCA explained variance | Fraction of the standardised training variance captured by the retained components |
| Aggregate Q² | One minus the sum of component LOO mean squared errors divided by the sum of component weight variances. A negative value indicates worse performance than the mean predictor. |
| Mean NLPD | Average negative log predictive density of the omitted weights. Compare like PCA ranks and weight scales. |
| Standardised residuals | Compare the histogram and ordinary and decorrelated quantile plots with a standard normal distribution. |
| Training RMSE | Median and 95th percentile of the per-spectrum errors for PCA alone and for LOO prediction |
| Test RMSE | Median per-spectrum errors and wavelength-dependent errors for the PCA projection and direct GP prediction |

### Why are there two curves?

The **PCA-only** curve measures how much information the retained basis loses when reconstructing the independent spectra. Each spectrum supplies its own weights by projection onto the basis.

The **model** curve uses weights predicted by the GP from the physical parameters. Its errors include both the limitations of the basis and the uncertainty in predicting the weights.

Read the curves at a wavelength of interest. Their vertical separation is a useful diagnostic, but subtracting two root mean square errors does not isolate a separate GP error. Both curves measure the size of a residual, and squaring has removed the sign.

### Decide what to change

| What you see | Next check |
| --- | --- |
| The PCA-only curve peaks at a line you need | The retained basis already loses structure there. Compare another PCA count with the same band and smoothing. |
| The PCA-only error is small but the GP curve rises at that line | Compare per-component Q² and the GP weight plots in [[Training Tool]]. Test a different kernel or optimiser on the same cases. |
| Standardised LOO residuals have variance above one | The weight errors are larger than predicted on average. Below one, the predicted errors are comparatively wide. Inspect the quantile plots for outlying components. |
| Most spectra fit well but a few have large residuals | Check the 95th percentile as well as the median. Select an affected **Grid point index** to see which features dominate. |

### How the plotted quantities are calculated

For component $k$, let $A_k$ be the inverse training covariance and $w_k$ the training weights. At grid point $i$ the LOO prediction and variance are

$$
\mu_{-i,k}=w_{ik}-\frac{(A_k w_k)_i}{(A_k)_{ii}},\qquad
\sigma^2_{-i,k}=\frac{1}{(A_k)_{ii}}.
$$

The reconstructed spectrum in PCA preprocessing units is $\hat f=w(E\odot\sigma_f)+\mu_f$, where $E$ contains the eigenspectra and $\mu_f,\sigma_f$ are the per-pixel training mean and standard deviation. At wavelength bin $j$ the plotted error is

$$
\mathrm{RMSE}_j=\sqrt{\frac{1}{N}\sum_i(f_{ij}-\hat f_{ij})^2}.
$$

For these errors, each spectrum has its own band mean divided out, or subtracted for log flux. The live explorer restores the original factors for display. Use the independent curves to assess shape recovery. To check absolute brightness, compare the predicted and simulated flux levels separately. See **What does normalisation before PCA preserve?** in [[Training Tool]].

The **Emulator Accuracy Score** combines explained variance $V$ and median LOO RMSE $R$ as $100\max(0,\min(1,V))\max(0,1-R)$. This score uses the training grid. A high percentage does not tell you the fraction of independent spectra that pass a test, or the probability that a fitted parameter is correct.

## Troubleshooting

If you have only a downloaded emulator, extract the training grid, restore the settings with **Load Existing Emulator** in [[Training Tool]] and use **Test PCA Reconstruction** to build the matching processed file. Check the displayed grid path before running.

A saved report retains component statistics but omits the full reconstruction arrays. Run Tier 1 again for the explorer and wavelength curves. If the test panel is absent, check for the CV boundary-layer limitation in step 3 before checking the paired directory, lookup table and matched run files.

## References

[[Training Tool]] · [[Benchmark Suite — Tier 2 Parameter Recovery]]
