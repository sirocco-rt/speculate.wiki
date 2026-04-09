# Quick Fit — Stage 2 Model Training

PCA decomposition and NN ensemble (or grid interpolation) training with Optuna hyperparameter optimisation.

> ← Back to [[Quick Fit]]

---

## Overview

Stage 2 takes the grid data and configuration from Stage 1, performs PCA dimensionality reduction on the spectral flux matrix, and trains a surrogate model that maps **physical parameters → PCA weights**.  At inference time, predicted weights are projected back through the eigenspectra to reconstruct a full spectrum.

---

## Pipeline

### 1. Flux Matrix Construction

The `flux_data` dictionary in the grid `.npz` is iterated in sorted key order.  For each entry, the flux array is trimmed to the wavelength window and the selected flux transform is applied (linear, log, or continuum-normalised).  Smoothing is applied if enabled.

The result is a flux matrix $\mathbf{F} \in \mathbb{R}^{N \times W}$ where $N$ is the number of grid spectra and $W$ is the number of wavelength pixels.

### 2. PCA Decomposition

The flux matrix is standardised per pixel:

$$\hat{f}_{ij} = \frac{f_{ij} - \mu_j}{\sigma_j}$$

where $\mu_j$ and $\sigma_j$ are the mean and standard deviation of pixel $j$ across all $N$ spectra.

`sklearn.decomposition.PCA` with $K$ components then produces:
- **Eigenspectra** $\mathbf{E} \in \mathbb{R}^{K \times W}$ — the principal spectral modes
- **Weights** $\mathbf{w} \in \mathbb{R}^{N \times K}$ — the projection of each grid spectrum onto the eigenspectra

The total variance explained is displayed after decomposition.

### 3. Input Normalisation

Grid parameters are min-max normalised to $[0, 1]$:

$$\hat{x}_i = \frac{x_i - x_{\min}}{x_{\max} - x_{\min}}$$

The scaler parameters ($x_{\min}$, $x_{\max}$, range) are stored within the exported model file so that identical normalisation can be applied at inference time.

---

## Neural Network Training

### Architecture

`QuickFitNN` is a configurable feed-forward network with:

| Feature | Options |
|---------|---------|
| **Activations** | ReLU, GELU, SiLU, Mish, LeakyReLU, Tanh, ELU |
| **Width patterns** | Constant, funnel (narrowing), expanding, bottleneck |
| **Regularisation** | Dropout (uniform / increasing / last-only), batch normalisation |
| **Skip connections** | Optional residual path from input to output |

### Optuna Hyperparameter Search

The **Optuna Trials** control (default 30) sets how many configurations are evaluated.  Each trial proposes a full architecture and training recipe, then evaluates it via **5-fold cross-validation** on the grid data:

| Hyperparameter | Search space |
|----------------|-------------|
| `n_layers` | 1 – 5 |
| `width_pattern` | constant, funnel, expanding, bottleneck |
| `activation` | ReLU, GELU, SiLU, Mish, LeakyReLU, Tanh, ELU |
| `dropout` | 0.0, 0.01, 0.05, 0.1, 0.15, 0.2, 0.3 |
| `dropout_strategy` | uniform, increasing, last_only |
| `batch_norm` | True / False |
| `skip_connections` | True / False |
| `lr` | $10^{-5}$ – $10^{-2}$ (log scale) |
| `weight_decay` | $10^{-7}$ – $10^{-2}$ (log scale) |
| `batch_size` | 16, 32, 64, 128, 256, full-batch |
| `optimizer` | Adam, AdamW, SGD+momentum |
| `lr_scheduler` | none, cosine annealing, reduce-on-plateau, one-cycle |
| `output_norm` | none, standard |

Trials that plateau are pruned early via Optuna's `MedianPruner`.  Each fold trains for up to 2 000 epochs with early stopping (patience = 50).

### Ensemble Training

After the search, the **Ensemble Size** control (default 5) determines how many independent models are trained using the best hyperparameters found by Optuna.  Each ensemble member:

1. Is initialised with a different random seed.
2. Trains on the **full** grid dataset (no holdout).
3. Uses the same early stopping strategy (patience = 50, max 2 000 epochs).
4. Saves the best checkpoint (lowest training loss).

At inference time, all ensemble members predict independently and the mean prediction is used.  The spread across members provides a lightweight uncertainty estimate.

---

## Grid Interpolation

If **Grid Interpolation (Linear)** is selected instead of the NN, a `scipy.interpolate.RegularGridInterpolator` with linear interpolation is fitted to each PCA component independently on the structured parameter grid.  No hyperparameter search is needed — fitting is near-instantaneous.  However, grid interpolation does not produce an ensemble, so no ensemble-spread uncertainty is available.

> **Note:** Grid interpolation requires the parameter grid to be structured (regular).  It works well for dense grids but may produce artefacts for sparse or irregular parameter spaces.

---

## Training Results

After training completes, Stage 2 displays:

- A **summary callout** with the number of models, PCA variance explained, and mean/min $R^2$ across components.
- A **per-component $R^2$ bar chart** — each bar shows how well the ensemble mean reproduces the PCA weights for that component on the training data.  Bars are green if $R^2 > 0.999$, orange otherwise.
- An expandable **Best Hyperparameters** accordion listing the Optuna-selected configuration.

---

## Model Export

The **Export Quick Fit Model** button saves a `.npz` file to `Grid-Emulator_Files/` with the tag `_qfnn_` (NN) or `_qfgrid_` (grid interpolation) replacing `_grid_` in the source filename.

The exported file is **self-contained** — it embeds everything needed for inference:

| Key | Description |
|-----|-------------|
| `model_type` | `"nn"` or `"grid_interp"` |
| `eigenspectra` | PCA eigenvectors $\mathbf{E}$ |
| `flux_mean`, `flux_std` | Per-pixel normalisation statistics |
| `wl` | Wavelength array (trimmed to training range) |
| `grid_points`, `weights` | Original training data |
| `param_names` | Parameter identifiers |
| `input_scaler_*` | Min-max normalisation parameters |
| `output_scaler_*` | Output standardisation (if used) |
| `model_N_state` | PyTorch state dict for each ensemble member |
| `model_N_config` | Architecture config (n_in, n_out, hidden sizes, etc.) |
| `best_hparams` | JSON-encoded Optuna best trial parameters |
| `scale`, `smoothing` | Flux transform settings used during training |
| `selected_param_indices` | Which parameter indices were included |

> **Tip:** The exported model file can be loaded directly in Stage 3 for inference without needing to retrain.
