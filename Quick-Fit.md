# Quick Fit

Fit an observed or simulated spectrum by minimising χ² with a neural network or a grid interpolator.

---

## Overview

Can any of the available winds account for your observation? [[Grid Inspector]] shows the simulations. Quick Fit searches between them for the parameters with the lowest χ².

At each trial point a neural network or grid interpolator predicts a spectrum from the weights of spectral patterns. Quick Fit applies extinction, distance scaling and continuum tilt. A flux discrepancy matters more where the quoted error is small.

Compare the solutions from different starting points before interpreting the lowest χ². Similar values of χ² can arise from different combinations of wind parameters.

## Availability

| Mode | Access |
| --- | --- |
| Local install | Train a model or load one from `Grid-Emulator_Files/`, fit spectra, export and optionally run Sirocco. |
| HuggingFace Space | Fit with a pre-trained model. The export buttons write to the server, so copy the summary before leaving. Training and direct Sirocco runs require a local install. |

## Workflow

1. [[Quick Fit — Stage 1 Grid Selection & Configuration]] — choose a pre-trained model or local grid.
2. [[Quick Fit — Stage 2 Model Training]] — train locally if you chose a grid. Skip this stage for a saved model.
3. [[Quick Fit — Stage 3 Inference]] — select an observation or test run, check the parameter limits and click **Run Quick Fit**.
4. [[Quick Fit — Stage 4 Results & Export]] — inspect the residuals, compare restarts and save the result.

### Choose a route

| What you have | What to do |
| --- | --- |
| A saved Quick Fit model covering your target | Start in Stage 1 and skip training. Check **Model Loaded** in Stage 3. |
| A complete local grid and a need for different axes, wavelength range or smoothing | Train in Stages 1 and 2. Use grid interpolation for a direct interpolation of the PCA weights or a network for a learned prediction. |
| Line profiles divided by a continuum | Load a continuum-normalised model. In Stage 3 use **linear** to pass the divided data through unchanged. |
| A reliable continuum slope but an unknown overall flux level | In the **development version**, choose a linear or log model and **Relative** calibration in Stage 3. In 0.6.0 you can compare continuum-divided profiles if you can forgo the slope. |
| A need for posterior intervals or correlations | Use a GP file and run [[Inference Tool]] locally. Its priors and residual covariance change the fit. |

## Controls

**Load Pre-trained Quick Fit Model** selects a neural network, three-member ensemble or linear interpolator. For local training, clear that selection and use **Train from Raw Grid**. The local **HuggingFace Space Mode** switch previews the hosted workflow in this notebook.

## Outputs

### Three numbers you may be tempted to call an error bar

| Quantity | What varied? | What can you infer? |
| --- | --- | --- |
| Error on a flux measurement | The uncertainty assigned to an observed pixel | How strongly a given flux discrepancy contributes to χ² |
| Scatter among restart solutions | The starting position of the optimiser | Whether the search keeps finding the same solution |
| **±1σ (Ensemble)** | The neural network used to predict the spectrum | How sensitive the fitted parameter is to the choice of member |

If you want an interval for a disc or wind parameter given your data and priors, use the [[Inference Tool]] with a GP emulator. For a table of point estimates, a JSON summary or a Sirocco parameter file, see [[Quick Fit — Stage 4 Results & Export]].

## Troubleshooting

On the Space, check the cache status if the list is empty. Locally, use [[Model Downloader]] to obtain a Quick Fit model. A GP emulator will only appear in the corresponding GP tools.

## References

[[Quick Start|Quick-Start]] · [[Model Downloader]] · [[Grid Inspector — Available Grids]] · [[Benchmark Suite]]
