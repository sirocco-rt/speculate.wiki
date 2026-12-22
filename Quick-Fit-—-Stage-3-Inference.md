# Quick Fit — Stage 3 Inference

Fit an observation or a test simulation within the chosen parameter bounds.

> ← Back to [[Quick Fit]]

---

## Overview

Use **Parameter Playground** to try a spectrum and **Parameter Configuration** to set the fit. Quick Fit minimises χ² within your bounds. A **Normal** row sets a start and two limits. Inside them only the spectrum contributes to the score. There is no prior weighting or fitted GP covariance.

## Availability

| Mode | Access |
| --- | --- |
| Local install | Select a pre-trained or locally trained model. |
| HuggingFace Space | Fit a cached model. Observation and test-grid inputs are available. |

## Workflow

1. If you chose a model in Stage 1 it is already selected. Otherwise use **Select Trained Quick Fit Model**. Check the model's scale, parameters and wavelength range.
2. Choose **Observation File** or **Test Grid** under **Data Source**. Open **View Selected Spectrum** to check the preview.
3. Set **Wavelength Range (Å)** and **Observation Flux Transform**. Check **Parameter Configuration** and tick **Fix** beside known values. For a free **Distance (pc)**, tick **I have entered the target distance and uncertainty**.
4. Try slider values in **Parameter Playground** if needed. Check the fit settings separately and click **Run Quick Fit**.

### Data sources

**Observation File** is the default. Use **Select Observation File** or follow **File format** in [[Quick Start]]. Give each upload a distinct name to avoid replacing an earlier reduction. Files in `observation_files/` without a `CV:` or `AGN:` prefix appear for both families. **Clear** deletes the file saved by the upload box. **Delete Selected** removes the selected upload. Bundled spectra are protected.

For an AGN grid, the **development version** preselects the HiBAL composite (`AGN:hibal_qso_composite.csv`) if available, otherwise the first file.

For **Test Grid**, choose **Select Test Grid Spectrum** and **Inclination (°)**. The angle starts at the model's fixed value or 55°. Quick Fit checks `sirocco_grids/<test-grid>/` and can fetch the lookup table and selected run from HuggingFace, trying `.spec.xz` before `.spec`.

Check the run and angle in **Test Grid Spectrum Loaded**. Without a run, the notebook can load a selected observation instead. Leave the parameters you want to recover free.

Use **Export ground truth to parameter playground** to preview the known inputs. In 0.6.0, avoid this export if the model includes CV boundary-layer axis 7 or 8. Set the [[fractions|Grid-Inspector-—-Available-Grids]] by hand for a visual check.

## Controls

| Control | Initial setting and effect |
| --- | --- |
| **Wavelength Range (Å)** | Starts 10 Å inside the model limits, with 1 Å steps. |
| **Observation Flux Transform** | **linear** passes data through. For raw fluxes match the model's **log** or **continuum-normalised** scale when offered. Quick Fit fits the observed continuum differently from the training continuum. Check broad lines. |
| Physical parameters | **Value** starts at the midpoint. **Min** and **Max** use training limits rounded to four decimal places. **GridInterp extrapolates** outside the trained range. |
| **Av** | 0 mag over 0–2. Fixed initially for test spectra. |
| **Distance (pc)** | 100 pc over 90–110 pc for an uncatalogued target. Fixed initially for test spectra and when the model or observation transform is continuum-normalised. |
| **cheb_1** | Continuum tilt. Free, initially 0 over −0.5 to 0.5. |
| **Optimizer** | CMA-ES, Nelder-Mead or L-BFGS-B. CMA-ES is the default. |
| **Max Iterations** | 20,000 per start, 100–50,000 in steps of 100. CMA-ES uses this as an evaluation budget. |
| **Restarts** | 3 total starts, adjustable from 1 to 10. The first uses the entered values clipped to the bounds. Later starts are random within them. |

### Starting values, bounds and fixed parameters

- **Uniform.** **Value** sets the first start. Keep **Min** and **Max** inside the training range. A sparse CV inclination axis stops at 80°.
- **Normal.** For a distance measurement $d$ with uncertainty $\sigma_d$, enter $d$ in **Center** and $d-2\sigma_d$ and $d+2\sigma_d$ in **−2σ** and **+2σ**, all in pc. These set the first start and hard bounds. The score gives no preference to the centre. In [[Inference Tool — Stage 2 Parameter Configuration]], the same fields set the width of a normal prior.
- **Fix.** The value bypasses the search bounds. Check it separately. For dereddened data fix **Av** at zero. To preserve the model slope fix **cheb_1** at zero.

### Flux calibration

**Observation Flux Transform** prepares the numbers in the file. Taking a logarithm preserves information about brightness. Dividing both flux and continuum by the same distance factor leaves their ratio unchanged, so a continuum-divided profile cannot constrain distance from its brightness.

**In 0.6.0** the model still receives a distance factor. For continuum-divided profiles set **Distance (pc)** to **100** and tick **Fix**. Check the number even if the box is already ticked. A bundled CV can retain its catalogue distance.

In the **development version**, use **Flux calibration** to tell Quick Fit which information survived the reduction.

| What you know | Choice | What the fit varies |
| --- | --- | --- |
| The absolute flux of one source | **Absolute** | Distance in pc for a CV or luminosity distance in Mpc for an AGN. Fix it if known. |
| The continuum slope and line strengths, with an unknown overall scale | **Relative** | One positive **Relative amplitude** multiplies the entire model. It cannot correct a wavelength-dependent calibration error. |
| Only the profiles relative to the continuum | Load a continuum-normalised model | Distance and calibration are greyed out. The multiplier stays at 1. Use **linear** if you already divided both flux and errors. |

**Relative amplitude** starts at 1 with **Min** 0.01 and **Max** 100. Estimate **Value** by dividing the observed continuum by the predicted continuum in the same band, using linear fluxes. Adjust the bounds to cover the plausible ratios and check whether the fit reaches either limit.

The five bundled AGN composites default to **Relative** with linear or log models. Each combines many quasars, so its flux cannot give a distance to one source. The [SDSS composites](https://sdss2.org/dr7/products/value_added/index.php) retain their continuum slopes ([Reichard et al. 2003, §3.1](https://arxiv.org/pdf/astro-ph/0308508#page=5)). Choose **continuum-normalised** with a matching model only if you want to divide that slope out.

### Choose an optimiser

**CMA-ES** explores several parameters together, starting with a spread of 20% of each search width. **Nelder-Mead** uses a derivative-free simplex with penalties outside the entered bounds. **L-BFGS-B** uses local gradients and explicit bounds. Compare restarts if the result depends on the initial values. To check one trial spectrum without optimising, use **Test NLL** in the playground.

### Flux and errors

Check the error band in **View Selected Spectrum** when the file includes **ERROR**. For missing, non-finite or non-positive uncertainties, Quick Fit estimates 5% of the continuum for observations and 2% for synthetic Sirocco spectra. Remove unwanted rows before uploading.

For **log**, positive fluxes use $\log_{10}F$. Non-positive fluxes use $\log_{10}(\max(|F|,10^{-30}))$. The error is divided by $\max(|F|,10^{-30})\ln 10$. **continuum-normalised** divides flux by a polynomial of degree at most five fitted in linear wavelength and flux, and errors by its absolute value.

The training spectra use a clipped quadratic in log wavelength and log flux. A broad trough can therefore have a different fitted continuum in the model and the observation. Inspect both sides of the line and check whether its depth changes when you widen the window.

In **0.6.0** the model uses Fitzpatrick extinction with $R_V=3.1$ when available, the tilt $1+c_1\lambda/\lambda_{\max}$ and the scale $(100/d)^2$ for $d$ in pc. These corrections apply in linear flux. Quick Fit interpolates the model at the observed wavelengths. This leaves the instrumental resolution unchanged.

## Outputs

The fit minimises

$$
\chi^2=\sum_i\left(\frac{F_{\rm obs,i}-F_{\rm model,i}}{\sigma_i}\right)^2.
$$

The playground's initial sliders are **Av** at 0 over 0–5, **Distance (pc)** at 100 over 10–1000 and **cheb_1** at 0 over −2 to 2. Their limits differ from the fit controls.

### Why does the playground give a different reduced χ²?

**Test NLL** in the playground reports $\chi^2/2+\tfrac12\sum_i\ln(2\pi\sigma_i^2)$ for the independent pixel errors. For a trial spectrum, the playground divides by the number of pixels alone. After a fit, the denominator is reduced by the number of free parameters, with a minimum of one. See [[Quick Fit — Stage 4 Results & Export]].

## Troubleshooting

If the fit stops, check for wavelength overlap and a confirmed free distance. For a missing test spectrum, check the local files and access to the paired dataset.

## References

[[Quick Fit — Stage 1 Grid Selection & Configuration]] · [[Quick Fit — Stage 4 Results & Export]] · [[Training Tool]]
