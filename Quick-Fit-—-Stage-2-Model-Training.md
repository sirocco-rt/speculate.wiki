# Quick Fit — Stage 2 Model Training

Reduce the grid with PCA, then fit a lightweight neural network or a linear grid interpolator to the PCA weights.

> ← Back to [[Quick Fit]]

---

## Overview

Stage 2 is the local training step. Every surrogate — single neural
network, three-member NN ensemble, or per-component
`RegularGridInterpolator` — starts from the same PCA-reduced
representation of the processed grid, with each wavelength pixel
standardised before the decomposition and parameter inputs min–max
normalised to `[0, 1]`. The neural-network path supports an optional
fixed Optuna search of 30 trials over architecture and optimiser
hyperparameters; the grid-interpolation path has no hyperparameters and
is fastest of the three. Trained models are written as self-contained
NPZ files into `Grid-Emulator_Files/` and can be reloaded by
[[Quick Fit — Stage 3 Inference]] without re-running training.

Stage 2 trains only from the selected processed regular grid. The paired
`*_testgrid_*` datasets are not consumed by Quick Fit training; they remain
available later as Stage 3 synthetic inputs and benchmark-style checks.

## Workflow

1. **Load or build the processed grid** for the exact Stage 1 configuration.
2. **Run PCA** on the flux matrix and store the eigenspectra, weights, mean, and standard deviation.
3. **Normalise the input grid coordinates** to `[0, 1]`.
4. **Train the selected surrogate**:
	- a neural network on PCA weights
	- or a linear grid interpolator on the same PCA weights
5. **Review the loss and fit summary**.

## PCA And Scaling

The processed grid flux matrix is standardised per wavelength pixel before PCA,

$$
\hat{f}_{ij} = \frac{f_{ij} - \mu_j}{\sigma_j},
$$

then reduced to the configured number of components. The selected parameter coordinates are min-max normalised so the surrogate sees a consistent input range at training and inference time.

## Neural-Network Path

`QuickFitNN` is a feed-forward PyTorch network that maps normalised parameters to PCA weights.

### Current Search And Default Behaviour

- A single NN trains on the full processed regular grid and reports a training-loss curve only.
- Ensemble members each use their own **90/10 random train/validation split** and random seed.
- Early stopping uses a patience of **50 epochs** on validation loss when a validation split exists, and on training loss for full-grid single-NN training.
- Max epochs come from the Stage 2 training control.
- If **Optuna Search** is enabled, the notebook runs **30 trials** on an internal 90/10 split to choose one NN architecture and hyperparameter recipe. Optuna does **not** search an ensemble objective. Instead, the selected recipe is passed to the final training path: one full-grid single NN if **Ensemble** is off, or a final three-member ensemble if **Ensemble** is on, with each member using its own 90/10 split and seed.
- If Optuna is disabled, the notebook uses a fixed default recipe.

### Optuna Search Space

| Hyperparameter | Current values |
|----------------|----------------|
| `n_layers` | 2 to 5 |
| `width_pattern` | `constant`, `expanding`, `funnel` |
| `activation` | `ReLU`, `LeakyReLU`, `GELU` |
| `dropout` | 0.0, 0.01, 0.05, 0.1 |
| `dropout_strategy` | `uniform`, `increasing`, `last_only` |
| `lr` | `1e-4` to `1e-2` on a log scale |
| `weight_decay` | `1e-7` to `1e-2` on a log scale |
| `batch_size` | 64, 128, 256 |

The current search keeps several settings fixed: batch normalisation is on, skip connections are off, the optimiser is AdamW, the scheduler is ReduceLROnPlateau, and the output weights are standardised.

### Fixed Default Recipe

When Optuna is off, the current default neural-network recipe is:

- 4 hidden layers of width 256
- ReLU activations
- dropout 0.01 with the `increasing` strategy
- AdamW with learning rate `1.5e-3`
- weight decay `5e-3`
- batch size 128
- ReduceLROnPlateau scheduler
- standardised output weights

### Ensemble Mode

If **Ensemble** is enabled, Quick Fit trains **3** neural-network members with different random seeds and different 90/10 train/validation splits drawn from the processed regular grid. The members share the same architecture and preprocessing, and their spread is later used as a lightweight uncertainty estimate.

## Grid-Interpolation Path

If **Grid Interpolation (Linear)** is selected, Quick Fit builds one `scipy.interpolate.RegularGridInterpolator` per PCA component. This path is fast and has no hyperparameter search, but it does not provide ensemble spread.

## Results

Stage 2 reports:

R² summary rows show the mean, minimum, and Bottom 5% value. Bottom 5% is the 5th percentile of the individual component or spectrum scores in that row.

- training status and live MSE traces, including validation traces only when the selected training mode has a validation split
- PCA variance retained by the selected component count
- per-component fit summary statistics
- regular-grid PCA-weight R² for the trained surrogate
- regular-grid flux R², computed by projecting the true and predicted regular-grid PCA weights back into the trained PCA reconstruction space and scoring each spectrum along wavelength
- test-grid flux R² when the paired local `*_testgrid_*` spectra and lookup table are available; this compares each test-grid spectrum with the emulator prediction at the lookup-table ground-truth parameters using the same flux preprocessing as training
- a per-wavelength RMSE panel with **Training Grid** and **Test Grid** tabs:
  - the training tab retains the regular-grid diagnostic (approximate
    neighbour-LOO for GI; full-grid training fit for a single NN)
  - the test tab uses direct final-flux residuals at the independent test-grid
    truth coordinates for both GI and NN
  - each tab shows a PCA-only curve alongside the full surrogate curve; on the
    test tab, the PCA-only curve is obtained by projecting the true test spectra
    through the stored training PCA basis
- the chosen hyperparameters when Optuna is enabled

At each wavelength, test-grid RMSE is the root-mean-square residual across all
processed test spectra. This per-wavelength mean-square aggregation is the
like-for-like statistic intended for comparisons with the GP Benchmark Suite
test-grid envelope. It is a reconstruction diagnostic, not an inference or
parameter-recovery score.

## Model Files

Quick Fit model exports are self-contained NPZ files under `Grid-Emulator_Files/`.

Current filename tags are:

- `_qfnn_` for a single neural network
- `_qfnn-ensemble_` for an ensemble neural network
- `_qfgi_` for grid interpolation

These files store the PCA basis, wavelength grid, scaler metadata, model configuration, and either neural-network weights or interpolation arrays so Stage 3 can reload them directly.
