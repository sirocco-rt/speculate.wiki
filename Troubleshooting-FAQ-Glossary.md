# Troubleshooting, FAQ and Glossary

Check the deployment, input files and fit diagnostics before repeating an analysis.

---

## Overview

**Why can I see a spectrum in Grid Inspector but still have no model to fit?** A `.spec` file contains a simulation and the lookup table gives its inputs. To predict spectra between simulations you also need a trained model. Use the filename guide in [[Model Downloader]] to choose one.

## Availability

| Mode | Tools |
| --- | --- |
| Local install | All seven sidebar entries, including training, inference and benchmarking |
| HuggingFace Space | Home, [[Grid Inspector]] and [[Quick Fit]] with pre-trained models |

## Workflow

1. Check the model's family and axes against [[Grid Inspector — Available Grids]]. Confirm that the wavelength range includes the lines of interest.
2. Open **View Selected Spectrum**. Check the flux scale and error column against [[Quick Start]].
3. Compare restarts and inspect the residuals in [[Quick Fit — Stage 4 Results & Export]] or [[Inference Tool — Stage 3 MLE]]. For posterior intervals, check the traces in [[Inference Tool — Stage 4 MCMC]].

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Only three tools appear | Turn off **HuggingFace Space Mode** if you are previewing locally. If the switch is missing, check whether `SPACE_ID` is set. |
| A local grid is missing or cannot be read | Look under `sirocco_grids/<dataset>/`. For training with the supplied readers, extract `run0.spec` and the required runs using [[Model Downloader]]. |
| No model appears | Check `Grid-Emulator_Files/`. GP files contain `_emu_`. Quick Fit files contain `_qfnn_`, `_qfnn-ensemble_` or `_qfgi_`. A processed grid is a separate file. |
| Upload fails | Open **Observation file format** and check UTF-8 encoding, unique column names, consistent row lengths and finite wavelengths and fluxes. See [[Quick Start]]. |
| An upload has disappeared | Clearing the upload box deletes its saved file. **Delete Selected** removes the selected upload. Bundled demonstrations are protected and filtered by family. |
| A large GP fit runs slowly | Check the free GPU memory and the inference cache estimate. When the cache cannot fit, the emulator can process one component at a time. A single block must still fit. |
| MCMC retains few draws | Compare **Steps** with the reported burn-in and thinning. Inspect the traces and increase the chain length if needed. See [[Inference Tool — Stage 4 MCMC]]. |
| Export controls are absent | Complete **Run Quick Fit** for Quick Fit exports or **Run MCMC** for Inference exports. Direct Sirocco runs also need a local installation. |

## FAQ

### Which fitting tool should I use?

Use [[Quick Fit]] for a χ² point estimate. An ensemble measures variation between network fits. Use [[Inference Tool]] for a GP likelihood with correlated residuals and posterior samples.

### The model says 100 pc. Is that a measurement of my target?

The reference spectrum is calculated at 100 pc. Leaving the distance fixed there multiplies the flux by one. The same number also appears as the starting centre for a new observation without catalogue information. Neither supplies a measured distance to your target. Check the row for the selected file, especially after changing from a demonstration to your own observation.

### Why did the depth of my line change?

Check **Observation Flux Transform**. If you already divided the spectrum and errors by the continuum, choose **linear** with a continuum-normalised model. If the tool fits the continuum, changing the wavelength interval can change its position. Compare the two sides of the line in [[Quick Fit — Stage 3 Inference]] or [[Inference Tool — Stage 1 Setup & Data Loading]].

### Why does the same wind have two different mass-loss rates?

In a CV fit, `Wind.mdot` is the wind mass-loss rate divided by the disc accretion rate. The Sirocco parameter file records both rates in solar masses per year. Multiply the fitted fraction by the disc rate in physical units to compare them. See [[Inference Tool — Export Results]].

### Why is my inclination missing or limited?

A model trained at one angle has no free inclination. A sparse or intermediate CV model reaches 80° even though the original spectra include 85°. Check the angle tag and axes in [[Grid Inspector — Available Grids]]. Changing the angle of a test spectrum leaves the emulator unchanged.

### Why do the error bars change when I change the wavelength range?

With missing measurement errors, Quick Fit and Inference can estimate the continuum again over the selected interval. Continuum division can also change the displayed errors. Tier 3 estimates missing errors on the input spectrum before cropping. Keep the same pixels and transform when comparing scores.

### Quick Fit says it converged. Why is the line still wrong?

The completion flag tells you that a combined result was assembled. Check **MLE Restart Best Fits** to see whether the searches agree. Inspect the residuals across the line and check which parameters reached a limit. See [[Quick Fit — Stage 4 Results & Export]].

### Why is a fitted value absent from the posterior CSV?

The Inference export contains one column per sampled parameter. Check the Stage 2 and Stage 4 freeze choices. To carry a parameter's uncertainty into a derived result, repeat the fit with that parameter free. See [[Inference Tool — Export Results]].

### Where are my results?

**On the Space**, copy the **Parameter Summary** and fit statistics before leaving. Quick Fit writes files to the server.

**Locally**, look in `exports/` for Quick Fit and Inference results. Inference lets you change **Output directory**. Benchmark reports go to `benchmark_results/`. Keep the associated Tier 3 files in `exports/`.

### Do I need Git LFS?

Git LFS retrieves the images and videos. You can use the numerical tools without those assets. See [[Installation]].

## Glossary

### Simulations and emulators

| Term | Meaning in Speculate |
| --- | --- |
| Grid | Sirocco simulations indexed by physical inputs. Each run can include several viewing angles. |
| Test grid | A paired set of simulations for independent reconstruction and parameter recovery checks. |
| Emulator | A model that predicts a spectrum from grid parameters. |
| PCA | Principal component analysis represents spectra as weighted combinations of eigenspectra. |
| GP | A Gaussian process predicts PCA weights. A separate covariance model can describe correlated spectral residuals. |

### Fitting and sampling

| Term | Meaning in Speculate |
| --- | --- |
| Prior | The distribution assigned to a parameter before including the spectrum. The Inference Tool uses it in the score and in sampling. |
| NLL | Negative log likelihood. The Inference optimiser includes a prior term. Quick Fit’s playground shows a Gaussian NLL based on independent pixel errors. |
| MLE | Maximum likelihood estimation. Speculate's **Run MLE** also includes the selected log priors. |
| MCMC | Markov chain Monte Carlo samples the posterior of the free parameters. |
| Posterior | The distribution of the free parameters after the fit has combined the spectral likelihood with the chosen priors. Each retained draw gives a set of parameters to use together. |
| Burn-in | Initial walker steps discarded before reporting the posterior. |
| Thinning | The interval between retained steps. Check the reported value when counting draws. |

### Testing a model

| Term | Meaning in Speculate |
| --- | --- |
| LOO | Leave-one-out prediction estimates each training point with its own weight observation omitted. |
| RMSE | Root mean square error. Check whether the average is over wavelengths, spectra or fitted targets. |
| EAS | Emulator Accuracy Score combines PCA explained variance with median LOO reconstruction error in Tier 1. |
| PPC | Posterior predictive check. Tier 3 reports the fraction of observed pixels inside the central 95% envelope of model fluxes from posterior draws. |

## References

[[Training Tool]] · [[Inference Tool — Export Results]] · [[Quick Fit — Stage 4 Results & Export]] · [[Benchmark Suite]]
