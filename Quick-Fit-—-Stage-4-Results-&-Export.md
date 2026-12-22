# Quick Fit — Stage 4 Results & Export

Inspect the best fit, compare the restarts and save the parameters.

> ← Back to [[Quick Fit]]

---

## Overview

**Best Fit** is the solution with the smallest χ². Before quoting a parameter, compare **MLE Restart Best Fits** with the limits you entered in Stage 3.

## Availability

| Mode | Access |
| --- | --- |
| Local install | Review and export the fit or run a Sirocco comparison. |
| HuggingFace Space | Review the fit and write exports to the app's filesystem. Direct Sirocco runs are hidden. |

## Workflow

1. Read **Quick Fit Complete** for χ², reduced χ², iterations, restarts and elapsed time. The combined result sets **Converged** to **Yes** when assembled. This flag alone cannot establish that the winning optimiser converged.
2. Compare the cyan observation with the orange best fit. Positive residuals indicate that the model underpredicts the observed flux. For an ensemble, the orange band spans the lowest and highest member predictions at the fitted parameters.
3. Check **Parameter Summary** and expand **MLE Restart Best Fits** to compare solutions. For test spectra, **Δ** is the best fit minus the known value. In 0.6.0 disregard Δ for [[CV boundary-layer axes 7 and 8|Grid-Inspector-—-Available-Grids]].
4. Use **Export to Parameter Playground** to inspect the solution or choose a file export below.

### Compare restarts

Read across **MLE Restart Best Fits**. Each column gives the best point found from one starting position. Compare χ² first, then look down the columns to see which parameters changed together.

| What you see | What to check |
| --- | --- |
| Similar χ² and similar parameters | Check the residuals across the lines that matter. Agreement between searches tells you about the repeatability of the solution. |
| Similar χ² with different parameters | Check which line profiles distinguish the solutions. Use [[Inference Tool]] to investigate correlations between the free parameters. |
| A value repeatedly reaches a limit | Compare your search limits with the training grid. Record which limit was reached when reporting the result. |

Increase **Restarts** to try more starting points. Increase **Max Iterations** if each search needs more time. Neither extends the training grid. If a result depends on a fixed parameter, repeat the fit with **Fix** cleared over a plausible range, provided the model includes that axis.

## Controls

> **Before exporting**, keep a copy of any earlier CSV or JSON for this model. A new export overwrites it, even for a different observation. On the Space, copy **Parameter Summary** and the fit statistics before leaving. The buttons save files on the server.

| Action | What you get | Path under `exports/` |
| --- | --- | --- |
| **Export CSV** | Parameter table | `quickfit_<model>.npz_params.csv` |
| **Export JSON** | Parameters, source model and fit statistics | `quickfit_<model>.npz_summary.json` |
| **Export .pf** | Physical inputs for Sirocco | `quickfit_export_YYYYMMDD_HHMMSS.pf` |
| **Run Sirocco Model** | A new comparison spectrum, locally only | `quickfit_sirocco_<timestamp>_<unique>/` |

TODO(verify): Check how long the Space retains exported files and whether sessions share them.

## Outputs

For $N$ fitted pixels and $p$ free parameters, the residuals and reduced χ² are

$$
r_i=\frac{F_{\rm obs,i}-F_{\rm model,i}}{\sigma_i},\qquad
\chi^2_\nu=\frac{\chi^2}{\max(1,N-p)}.
$$

### Which wavelengths drive the fit?

Each pixel contributes $r_i^2$ to χ². For an isolated peak in **Normalised Residuals**, check the quoted uncertainty. For several residuals of the same sign across a line, compare the centre, width and depth in **Best-Fit Spectrum Overlay**. If several lines are displaced together, check the wavelength frame.

To test how much one line matters, repeat the fit with a different **Wavelength Range (Å)**. Compare parameters and profiles over the common wavelengths. Removing pixels alone can lower the total χ², and changing the interval can change the fitted continuum.

### What does the ensemble error mean?

The orange band asks how much the networks disagree **at the same parameters**. The parameter table asks what happens if you **fit the data again with each network**. Grid interpolation has no network members, so it gives no ensemble spread.

**±1σ (Ensemble)** is the standard deviation of the parameter values obtained by refitting the individual networks. A dash means the parameter was fixed or fewer than two member fits were available. This spread measures sensitivity to the network. Each refit starts at the combined solution and allows up to 2,000 iterations. The refits use Nelder-Mead when selected, otherwise L-BFGS-B, even for a combined CMA-ES fit.

### File contents

- The CSV contains `parameter`, `value`, `fixed` and `ensemble_1sigma`. The JSON adds the source model, χ² and convergence flag. Both include a fixed inclination when available.
- The `.pf` uses the appropriate grid template, physical inputs and fitted or fixed viewing angle. The header records defaulted axes and nuisance settings.
- A local rerun adds a purple comparison when the parameter vector matches the displayed fit. The native and reduced spectra and logs stay in the run directory.

Keep the observation and model filenames with the fitted wavelength interval, excluded pixels, transform, errors, bounds, fixed values, optimiser and number of starts. You will need these settings to repeat the fit.

### Does Sirocco reproduce the fitted profile?

Use **Run Sirocco Model** at the fitted point. If the emulator and Sirocco disagree, check the physical inputs, viewing angle and flux scale first. If both miss the same observed feature, investigate the data and the wind model before changing the interpolation.

Check the ionisation cycles and recurring diagnostic messages in the new run. The optimiser's completion flag tells you nothing about whether the radiative transfer calculation has settled. See [Evaluating a Sirocco calculation](https://sirocco-rt.readthedocs.io/en/latest/output/evaluation.html).

## Troubleshooting

If two solutions have similar χ² but different wind parameters, compare their residuals in the lines of interest. For a joint uncertainty estimate, use [[Inference Tool]] with a matching GP model. A small spread across networks alone cannot resolve that ambiguity.

**Sirocco CPUs** starts at half the detected CPU count rounded down, with a minimum of one. If the button is disabled, check for `sirocco` and `Setup_Sirocco_Dir`. Choose one CPU if `mpirun` is unavailable. After changing the fit, run Sirocco again for a matching comparison.

## References

[[Quick Fit — Stage 3 Inference]] · [[Inference Tool — Export Results]] · [[Benchmark Suite — Tier 1 Grid Reconstruction]]
