# Quick Start

Fit your spectrum with a pre-trained Quick Fit model and check which parameters the data constrain.

---

## Overview

Use a bundled spectrum or upload your own. A pre-trained model lets you skip training and fit the spectrum without a raw grid or a Sirocco installation.

## Availability

| Mode | Getting started |
| --- | --- |
| Local install | Activate the environment from [[Installation]]. Run `python run.py` from the repository root. |
| HuggingFace Space | Open the [Speculate Space](https://huggingface.co/spaces/Sirocco-rt/Speculate), choose **Quick Fit** and wait for the model list. |

## Workflow

### 1. Choose a model

If you need a local model, open [[Model Downloader]], choose **Specific model** and click **Download Selected Models**. On the Space, check the cache message if the list is empty.

In **Quick Fit**, open **Load Pre-trained Quick Fit Model** in Stage 1. Choose a model for a cataclysmic variable (CV) or active galactic nucleus (AGN). To measure inclination, select a model in which it varies.

Go straight to Stage 3. Check **Scale** and **Wavelength** under **Model Loaded**. Allow for the 10 Å excluded at each end and leave continuum on both sides of the line.

### 2. Load the observation

Set **Data Source** to **Observation File**. For a bundled spectrum, use **Select Observation File** and go to step 3. For your own spectrum, prepare the table below. Use a local installation for private data.

#### File format

Quick Fit, Grid Inspector and Inference accept UTF-8 CSV or TXT files. Separate columns consistently with commas or whitespace.

| Column | What to supply |
| --- | --- |
| **WAVELENGTH** | Positive wavelengths in Å in the model's wavelength frame. Apply any redshift correction before uploading. |
| **FLUX** | For an absolute fit, supply $F_\lambda$ in erg s⁻¹ cm⁻² Å⁻¹. For a continuum-divided profile, supply the dimensionless ratio. |
| **ERROR** (optional) | Positive 1σ uncertainties in the same units as the flux. Convert variance $V$ to $\sqrt V$ or positive inverse variance $W$ to $1/\sqrt W$. |

Headers are case-insensitive. Name any extra columns. Without headers, use exactly two or three columns in the order shown. Speculate sorts by wavelength and ignores blank lines and comments beginning with `#`.

**Before uploading**, omit flagged pixels. A quality flag or zero error leaves the row in the fit. Give each reduction a distinct name to avoid overwriting a file. Upload the table and select its name. Use the selector to switch files. **Clear** deletes the upload.

### 3. Match the flux scale

| What you want to fit | Model | **Observation Flux Transform** |
| --- | --- | --- |
| Absolute flux and line profiles | Linear | **linear** (default) |
| The same spectrum in log flux | Log | **log** with linear fluxes and errors. Check non-positive pixels first. |
| Line profiles relative to the continuum | Continuum-normalised | **continuum-normalised** for the original spectrum. Use **linear** if you already divided both flux and errors by the continuum. |

Set **Wavelength Range (Å)** and open **View Selected Spectrum**. Check the line positions and the continuum on either side. If you know the slope but lack an absolute calibration, see **Flux calibration** in [[Quick Fit — Stage 3 Inference]] for the development version's **Relative** option.

### 4. Set the search limits and run the fit

In **Parameter Configuration**, tick **Fix** to hold a value constant. For a **Normal** row, **Center** sets the first starting value. **−2σ** and **+2σ** set hard limits.

- **Absolute flux.** For a free **Distance (pc)**, enter your measurement and tick **I have entered the target distance and uncertainty**.
- **Continuum-divided profiles.** In **0.6.0**, set **Distance (pc)** to **100** and tick **Fix** for a unit multiplier. The development version applies this automatically.

**Parameter Playground** previews a trial spectrum. Check **Parameter Configuration** before clicking **Run Quick Fit**.

## Controls

| Control | Default | When to change it |
| --- | --- | --- |
| **Optimizer** | CMA-ES | Choose Nelder-Mead or L-BFGS-B for a local search. |
| **Restarts** | 3 | Increase to try more starting points. The first uses your values. The rest start at random within the limits. |
| **Max Iterations** | 20,000 | Increase for a longer search at each start. CMA-ES counts function evaluations. |

## Outputs

1. Compare line positions, widths and depths in **Best-Fit Spectrum Overlay**. Look for systematic differences across the line in **Normalised Residuals**.
2. Compare **Parameter Summary** with your search limits. Expand **MLE Restart Best Fits** to check whether different starting points give the same solution.
3. If several solutions give similar χ², compare the profiles where they differ. See [[Quick Fit — Stage 4 Results & Export]] before quoting the result.

**On the Space**, copy **Parameter Summary** and the fit statistics before leaving. The export buttons write to the server.

For posterior intervals and parameter correlations, run a separate fit locally with a Gaussian-process emulator in [[Inference Tool]].

## Troubleshooting

- **A parameter is missing.** Check the axes in [[Quick Fit — Stage 1 Grid Selection & Configuration]]. **Fixed Inclination** means the model covers one angle.
- **The line looks too shallow or too deep.** Check for a second continuum division and an unintended distance factor. Inspect the uncertainties across the line.

## References

[[Installation]] · [[Grid Inspector]] · [[Training Tool]] · [[Benchmark Suite]] · [[Troubleshooting, FAQ and Glossary|Troubleshooting-FAQ-Glossary]]
