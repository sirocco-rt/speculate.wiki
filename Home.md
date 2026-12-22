# Speculate

Use Speculate 0.6.0 to investigate the disc wind in an observed system with a library of Sirocco spectra.

---

## Overview

The shape of a wind line depends on both the outflow and the angle from which you view it. To estimate the wind mass-loss rate, you need to know how strongly the viewing angle affects the same profile.

With Sirocco, you specify the disc, the wind and the viewing angle and calculate a spectrum. With Speculate, you can start at the other end, with the spectrum. A **grid** contains Sirocco calculations for a range of physical conditions. An **emulator** uses these calculations to predict spectra between the grid points. This makes it practical to try many combinations of parameters in a fit.

There are two questions to keep in mind. Can the family of wind models you have chosen account for the observations? And how well does the emulator reproduce a Sirocco calculation at the parameters you infer? The tools below let you investigate both.

## Availability

| Mode | What you can do |
| --- | --- |
| Local install | Inspect and download grids, train emulators, fit observations, sample the posterior and run benchmarks. With Sirocco installed, you can also calculate a new spectrum. |
| HuggingFace Space | Explore published grids and fit a spectrum with a pre-trained Quick Fit model. |

## Workflow

### A first look at a wind

Open the [Speculate Space](https://huggingface.co/spaces/Sirocco-rt/Speculate) or follow [[Installation]]. From the [[Home Tab]], open [[Grid Inspector]]. Pin a spectrum and change the inclination to see the same wind along different lines of sight. See [[Grid Inspector — Available Grids]] for the cataclysmic variable (CV) and active galactic nucleus (AGN) grids and the physical quantities they cover.

### Fitting a spectrum

Start with [[Quick Start]] to choose a pre-trained model, prepare your observation and fit a spectrum. If you already know which result you need, go straight to the relevant tab.

| If you need… | Use | What to look for |
| --- | --- | --- |
| A first estimate of the wind parameters | [[Quick Fit]] | Compare the fitted line profiles and the solutions from different starting points. |
| Uncertainties and correlations between parameters | [[Inference Tool]] | Use the joint posterior to check which wind mass-loss rates are allowed at each inclination. |
| A different spectral band or set of free parameters | [[Model Downloader]], then [[Training Tool]] or [[Quick Fit]] | Check that the original simulations cover the required wavelengths and physical conditions. |

### Checking the result

First inspect the spectral feature you want to measure. A fit can follow the continuum closely and still miss the edge of an absorption trough. In [[Quick Fit — Stage 4 Results & Export]], compare the residuals and the solutions from different starting points. For a posterior interval, check how well the chains have explored the allowed parameters in [[Inference Tool — Stage 4 MCMC]].

Use the [[Benchmark Suite]] to test the emulator against independent Sirocco spectra or compare a fitted model with a fresh Sirocco calculation.

> **For publication**, the [Sirocco documentation](https://github.com/sirocco-rt/sirocco/blob/995d5c5769929c7a6e40a8f016d36f3e0ab2f095/docs/sphinx/source/speculate.rst#L12-L23) recommends generating the model spectra with the full radiative transfer calculation. See [[Inference Tool — Export Results]] or [[Quick Fit — Stage 4 Results & Export]] for the parameter file and direct simulation options.

## References

- [[Troubleshooting, FAQ and Glossary|Troubleshooting-FAQ-Glossary]]
- [[Developer Notes]] · [[Developer Notes — Commit Conventions]] · [[Developer Notes — Editing Documentation]] · [[Developer Notes — Adding New Grids]]
- [Sirocco documentation](https://sirocco-rt.readthedocs.io/en/latest/) · [How to cite Speculate](https://github.com/sirocco-rt/speculate/blob/main/CITATION.cff)
