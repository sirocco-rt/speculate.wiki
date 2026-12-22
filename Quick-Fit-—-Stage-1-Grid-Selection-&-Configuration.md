# Quick Fit — Stage 1 Grid Selection & Configuration

Choose a saved model or specify which spectra and parameters to use for training.

> ← Back to [[Quick Fit]]

---

## Overview

There are two starting points. If a colleague gives you a Quick Fit file, the principal components, wavelength grid and prediction method are already in it. You can go directly from selecting that file to fitting a spectrum. If you have the Sirocco runs themselves, you can decide which part of the library to use to build a model.

The important distinction is between a decision you make **once for the model** and a decision you can make **afresh for each observation**.

## Availability

| Mode | Access |
| --- | --- |
| Local install | Use either route. |
| HuggingFace Space | Choose a cached pre-trained model. The raw grid and training settings are hidden. |

## Workflow

### Load a saved model

Open **Load Pre-trained Quick Fit Model**. Choose **NN** for one neural network, **NN-Ensemble** for separate member refits or **GridInterp** to interpolate between neighbouring simulations. The filename guide in [[Model Downloader]] explains the parameter numbers, scale and wavelength limits.

Go to [[Quick Fit — Stage 3 Inference]]. Check **Scale** and **Wavelength** under **Model Loaded** and look for the axes you need in **Parameter Configuration**. If you see **Fixed Inclination**, every prediction uses that angle. Choose another model if you want to fit it.

### Train from a local grid

1. Leave the pre-trained selector at **— None —**. **Train from Raw Grid** prefers `speculate_cv_no-bl_grid_v87f` if present, otherwise the first available grid.
2. Use **Select parameters to include** to vary the physical axes and inclination. The default includes every axis in the table below. Remove inclination to show **Fixed Inclination**, initially 55°.
3. Choose the preprocessing and **Model Type**. Click **Test PCA Reconstruction** to check the retained variance, then go to [[Quick Fit — Stage 2 Model Training]].

## Controls

| Grid | Physical axes | Full inclination axis |
| --- | --- | --- |
| CV without boundary layer | 1–6 | 11 |
| CV with boundary layer | 1–8 | 11 |
| AGN | 1–8, with AGN-specific meanings | 10 |

See [[Grid Inspector — Available Grids]] for physical values and angles. Keep the axes you want to fit or fix to target-specific values. Removing an axis during training uses its grid default for every prediction. To test several possible inclinations, keep the full inclination axis and set **Fix** separately in Stage 3.

| Control | Initial setting and alternatives |
| --- | --- |
| **Min Wavelength (Å)** and **Max Wavelength (Å)** | 850 and 1850. Each accepts 800–8000 in 1 Å steps. |
| **Flux Scale** | **linear**, with **log** and **continuum-normalised** available |
| **Smooth Spectra** | Off. Gaussian σ = 2 pixels when enabled. |
| **PCA Components** | 10, adjustable from 2 to 30 |
| **Model Type** | **Neural Network** or **Grid Interpolation (Linear)**. Neural Network is the default. |
| **Ensemble** and **Optuna Search** | Both off. Visible only for a neural network. |

### Should I train at a fixed inclination?

Use **Fixed Inclination** when you need a single viewing angle available in the Sirocco file. This reduces the number of spectra used in training.

Keep an inclination axis if your measured angle lies between the available columns or if its uncertainty matters. In Stage 3, enter the angle and tick **Fix** to hold it constant, or leave it free to explore its allowed range. The same trained model supports both choices.

The distinction also applies to wavelength. Training on a broad band allows you to fit a smaller part of it later. Expanding the fitting window beyond a trained boundary requires a different model.

### Choose the model type

| If you want to… | Setting | Consequence |
| --- | --- | --- |
| Interpolate between neighbouring simulations | **Grid Interpolation (Linear)** | Requires every combination of the selected axes. There are no network epochs or member refits. |
| Train one predictor on the full grid | **Neural Network** with **Ensemble** off | The final network uses every row. Use the independent test grid to check predictions between training points. |
| Measure sensitivity to the network | Enable **Ensemble** | Trains three members and adds separate member refits during inference. |
| Search for network settings | Enable **Optuna Search** | Adds 30 trials before the final training. Use this when you can afford the additional training runs. |

### Choose the band and flux scale

Choose **linear** or **log** to retain the continuum slope. Use **continuum-normalised** to measure line profiles relative to the local continuum. Dividing out the continuum removes the absolute brightness information that would otherwise constrain distance.

For a narrow line, compare smoothed and unsmoothed spectra in [[Grid Inspector]] before training. The smoothing width is measured in simulation pixels. Check the instrumental resolution of your observation separately. Leave space for the continuum and the 10 Å excluded at each end in Stage 3.

## Outputs

The PCA test builds or reuses a processed grid under `Grid-Emulator_Files/` and reports the explained variance and component count. The grid filename includes the fixed angle when applicable. Changing the component count alone lets you repeat the test on the same processed spectra. Changing the wavelength interval or smoothing selects a different processed grid.

## Troubleshooting

If you cannot select a raw grid locally, clear the pre-trained choice and check the Space mode switch. Use [[Model Downloader]] to extract a registered production grid into `sirocco_grids/`.

## References

[[Training Tool]] · [[Quick Start]]
