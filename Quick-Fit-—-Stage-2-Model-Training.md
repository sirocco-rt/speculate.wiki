# Quick Fit — Stage 2 Model Training

Train a model of the PCA weights and check its reconstruction errors.

> ← Back to [[Quick Fit]]

---

## Overview

For a spectrum at 57°, **Grid Interpolation (Linear)** uses the principal component weights at 55° and 60° if they are the neighbouring angles. **Neural Network** learns how the weights vary across the training set.

Both methods use the same preparation. For linear and continuum-normalised spectra, each spectrum is divided by its mean. For log spectra, the mean log flux is subtracted. Each wavelength bin is then centred and scaled across the grid before PCA. The [[Training Tool]] shows what happens to a line profile when too few components are retained.

## Availability

| Mode | Access |
| --- | --- |
| Local install | Train from a registered grid. Saved models skip this stage. |
| HuggingFace Space | Training is hidden. Continue to [[Quick Fit — Stage 3 Inference]]. |

## Workflow

1. Check the Stage 1 settings and variance test. For neural networks, choose whether to train an ensemble or search for hyperparameters.
2. **Save a copy of any model you want to keep.** Tuning settings are absent from filenames. Click **Train Emulator** to build any missing processed grid and save the new model.
3. Review the variance, loss and reconstruction diagnostics. Check the saved filename before selecting the model in Stage 3.

## Controls

| Control | Effect |
| --- | --- |
| **Use GPU** | Off by default. Available for neural network training when CUDA is detected. |
| **Live Loss Plot** | On by default. Shows training progress for neural networks. |
| **Max Epochs** | 2,000 per network, from 100 to 10,000 in steps of 100. Hidden for interpolation. |
| **Ensemble (multiple members)** | Off. Trains three networks with separate random seeds and approximately 90/10 training and validation splits. |
| **Optuna Search (hyperparameter tuning)** | Off. Runs 30 trials using a common 90/10 split. The selected settings apply to the final single network or ensemble. |

A single final network trains on the full grid. Early stopping uses validation mean squared error when available and training error otherwise. Training stops after 50 epochs without sufficient improvement.

### Which error should guide the next run?

Check **Test Grid** first when available. In 0.6.0, disregard the test-grid model curve and R² if the model includes [[CV boundary-layer axis 7 or 8|Grid-Inspector-—-Available-Grids]]. The model receives the wrong input units.

The neural-network training curve and the interpolator's neighbour estimate use different tests. Compare the two model types on the same independent spectra, wavelength range, flux scale and smoothing.

- **Both curves show a peak at your line.** Check whether the PCA-only reconstruction already misses the feature. Repeat **Test PCA Reconstruction** with more components and examine the line again.
- **Only the model curve shows a large error.** Inspect the weight predictions along the relevant axes. Compare another model type with the same PCA count before increasing it.
- **The mean R² looks good but Bottom 5% is low.** Inspect the component scores and the wavelength-dependent residuals. The average can hide a poorly reproduced feature.

The validation splits used for network training divide the rows of the production grid. Several rows can come from one simulation viewed at different angles. The paired test grid uses separate runs.

### What does the loss curve tell me?

A single network's loss measures the training rows. Each ensemble member also predicts withheld rows. If training loss falls while validation loss rises, the extra epochs help only the training rows. Early stopping follows the validation loss when available.

### Network settings

| Setting | Without Optuna | Optuna trials |
| --- | --- | --- |
| Hidden layers | 4 of width 256 | 2–5 layers. Constant widths of 32, 64, 128 or 256. Expanding from 32 or 64 up to 512, or narrowing from 128, 256 or 512 down to 32. |
| Activation | ReLU | ReLU, LeakyReLU or GELU |
| Dropout | Increasing to 0.01 | 0, 0.01, 0.05 or 0.1, uniform, increasing or last layer only |
| Learning rate | 0.0015 | 10⁻⁴–10⁻², log scale |
| Weight decay | 0.005 | 10⁻⁷–10⁻², log scale |
| Batch size | 128 | 64, 128 or 256 |

Both use batch normalisation, standardised PCA weights, AdamW and a learning rate that decreases on a plateau. Skip connections are off. Optuna prunes trials above an estimated 250,000 parameters.

### Grid interpolation

**Grid Interpolation (Linear)** requires a complete Cartesian grid. In other words, if you select two physical axes, there must be a spectrum for every combination of their grid values, at every selected angle.

For an inclination $i$ between two adjacent angles $i_1$ and $i_2$, the nearer angle contributes more to the prediction. With the other parameters held at grid points, the weight of principal component $k$ is

$$
w_k(i)=(1-t)w_k(i_1)+t\,w_k(i_2),\qquad t=\frac{i-i_1}{i_2-i_1}.
$$

Between grid points in several parameters, the same linear interpolation applies along each axis.

### How is the flux level restored?

In **0.6.0**, Quick Fit interpolates the band mean separately from the component weights. For positive linear-flux means it interpolates their logarithms and converts back. Taking the same weighted sum of the original spectra can therefore give a different flux. For a log model, Quick Fit adds the interpolated mean log flux. See [[Training Tool]] for the equations.

Each member of an ensemble uses the same band mean at a given point. If interpolation fails, Quick Fit can use the nearest stored mean. A model without stored factors leaves the reconstruction on its existing scale. Check the absolute level separately if the line shapes agree but the flux looks wrong.

## Outputs

- The summary gives the mean, minimum and fifth percentile (**Bottom 5%**) of the component or spectrum R² values. For interpolation, the regular-grid check estimates each omitted point from its immediate neighbours for up to 500 points.
- **Training Grid** combines PCA truncation and weight-prediction root mean square errors (RMSE) in quadrature. **Test Grid** compares independent, mean-scaled spectra at their known inputs with the PCA-only reconstruction and the model prediction. These curves measure spectral shape. They do not test recovery of the absolute band mean.
- **Varying Parameter (X-axis)** and **Fixed Grid Position** select a slice through the grid. **From Component** and **To Component** select the weights to inspect.
- Training automatically saves a `.npz` in `Grid-Emulator_Files/`. The tags are `_qfnn_`, `_qfnn-ensemble_` and `_qfgi_`. **Re-export Quick Fit Model** writes the same path. Optuna also writes `<grid>_optuna_report_<timestamp>.json` there.

In the regular-grid results, read **PCA-weight R²** as a comparison across simulations for one component. **Flux R²** instead compares wavelength bins within one spectrum. A model can reproduce most of the spectral variation and still miss a particular component. The per-wavelength RMSE plot tells you where that matters.

## Troubleshooting

If the test diagnostic is unavailable, check the paired local directory for `grid_run_lookup_table.parquet` and `.spec` or `.spec.xz` files. Stage 3 can download an individual test case even when this local diagnostic is unavailable. For an irregular-grid error, check that all selected combinations are present before using interpolation.

## References

[[Quick Fit — Stage 1 Grid Selection & Configuration]] · [[Quick Fit — Stage 3 Inference]]
