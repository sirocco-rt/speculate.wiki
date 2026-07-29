# Quick Fit — Stage 4 Results & Export

Review the χ² fit, inspect the best-fit overlay and residuals, and export the fitted parameter set.

> ← Back to [[Quick Fit]]

---

## Overview

Stage 4 is the inspection and export endpoint of the Quick Fit workflow.
It presents the convergence summary from Stage 3, an interactive
spectrum overlay (with an ensemble envelope when applicable), the
normalised residual scatter, and a parameter table that includes the
±1σ ensemble spread for NN ensemble models. When MLE restarts are enabled,
an additional restart table reports the best χ² and parameter values found by
each restart attempt. A **Export to Parameter Playground** button copies the
MLE best-fit values into the Stage 3 playground sliders so the same spectrum
can be inspected interactively. Three export buttons write
into `exports/`: a CSV of best-fit values plus ensemble σ, a JSON
summary including χ² and convergence flag, and a Sirocco `.pf`
template suitable for a follow-up Sirocco run. A fourth control runs that
best-fit `.pf` directly and adds the Sirocco spectrum to the overlay.

The ensemble spread reported here is a model-consistency diagnostic, not
a posterior uncertainty. For posterior-grade uncertainties, run the
result through the [[Inference Tool]].

---

## Convergence Summary

The status callout currently reports:

| Metric | Description |
|--------|-------------|
| **χ²** | Raw chi-squared value at the best-fit point |
| **Reduced χ²** | $\chi^2_\nu = \chi^2 / (N_{\text{data}} - N_{\text{free}})$ — values near 1 indicate a good fit |
| **Iterations** | Number of optimiser iterations/evaluations recorded for the selected run |
| **Restarts** | Number of restart attempts used in Stage 3 |
| **Time** | Wall-clock time for the optimisation |
| **Converged** | Whether the optimiser reported successful convergence |

---

## Parameter Playground Handoff

Click **Export to Parameter Playground** to load the MLE best-fit physical
parameters and nuisance parameters into the Quick Fit Parameter Playground.
The playground sliders are reset to those fitted values and the playground
spectrum updates through the normal notebook reactivity. This is only an
inspection shortcut; it does not rerun the optimiser or change exported files
until you run or export from the relevant controls.

---

## Best-Fit Spectrum Overlay

An interactive Altair chart overlays:

- **Cyan line** — the observation (within the fitted wavelength window and flux transform)
- **Orange line** — the best-fit emulated spectrum after nuisance-parameter corrections (extinction, Chebyshev, flux scaling)
- **Orange shaded band** — the min/max envelope across processed ensemble members when multiple NN models are available
- **Solid purple line** — the native Sirocco model after clicking **Run Sirocco Model**, transformed with the same fitted nuisance parameters

The nuisance corrections are applied in the same order as the notebook implementation:

1. undo log space if needed
2. apply extinction
3. apply the first-order Chebyshev tilt
4. apply the multiplicative `log_scale`
5. transform back to log space if required

Both the observation and model are plotted on the same flux scale used during fitting.

For single-model NN or grid-interpolation fits, the band collapses onto the best-fit line.

---

## Normalised Residuals

Below the overlay, a scatter plot shows the normalised residuals:

$$r_i = \frac{f_{\text{obs},i} - f_{\text{model},i}}{\sigma_i}$$

A dashed grey line at $r = 0$ is shown for reference.  Ideally, residuals should be randomly scattered around zero with no systematic trends.  Common patterns to watch for:

| Pattern | Possible cause |
|---------|---------------|
| Systematic tilt | Try enabling `cheb_1` in the parameter configuration |
| Large residuals at specific lines | The PCA basis may not have enough components to capture narrow features |
| Overall offset | Check the `log_scale` parameter range |

---

## Parameter Summary Table

The parameter table currently shows:

| Column | Description |
|--------|-------------|
| **Parameter** | Human-readable name |
| **Best Fit** | Value at the chi-squared minimum |
| **±1σ (Ensemble)** | Standard deviation of the re-fit best values across individual ensemble members when available |
| **Ground Truth** | Test-grid lookup-table value, shown only for test-grid spectra |
| **Δ** | Best Fit minus Ground Truth, shown only for test-grid spectra |

Rows show `—` for the ensemble column when:

- the parameter was not active in the fit
- the model is not an NN ensemble
- there is only one fitted model to compare

This spread is not a posterior uncertainty; it is only an ensemble-consistency summary.

## MLE Restart Best Fits

When Stage 3 runs one or more restarts, the results include an **MLE Restart Best Fits** accordion.  The first row reports the best χ² from each restart.  Subsequent rows report the fitted value of every Quick Fit parameter for each restart column, so repeated local minima or divergent restart solutions can be spotted before exporting a result.

---

## Export

Stage 4 exposes three file-export buttons plus a direct Sirocco model run.

### CSV Export

Writes `quickfit_<source_model>_params.csv` to `exports/` with columns:

- `parameter`
- `value`
- `ensemble_1sigma`

### JSON Export

Writes `quickfit_<source_model>_summary.json` to `exports/`. The file records:

```json
{
  "source_model": "speculate_cv_no-bl_grid_v87f_qfnn_12345610_linear.npz",
  "chi2": 142.35,
  "converged": true,
  "parameters": {
    "disk.mdot": {
      "value": -8.234,
      "fixed": false,
      "ensemble_1sigma": 0.008
    }
  }
}
```

### Sirocco Parameter File (.pf) Export

Writes `quickfit_export_<timestamp>.pf` to `exports/`.

Current behaviour:

- converts the fitted physical emulator parameters back to Sirocco units with `emulator_to_physical(...)`
- reconstructs the grid name from the source model filename by stripping the `_qfnn_`, `_qfnn-ensemble_`, or `_qfgi_` tag
- writes nuisance parameters into the header block as comments

### Run Sirocco Model

The **Run Sirocco Model** button appears immediately beside **Export .pf**.
It is green and enabled when the Tier 3 runtime check finds both `sirocco` and
`Setup_Sirocco_Dir`; it is red and disabled when either command is unavailable.
Speculate also checks for a sibling `sirocco/` installation and configures the
current process from it in the same way as the Tier 3 benchmark.

The local workflow shows a **Sirocco CPUs** slider beside the run button. It
defaults to half of the detected logical CPUs and can be set from 1 through the
host CPU count. Selecting more than one CPU also requires `mpirun`; the button
turns red if that command is unavailable.

Clicking the button writes the current best-fit `.pf`, runs Sirocco with one
or more selected CPUs, reduces the native `.spec` diagnostics so the sole
fitted-inclination observer column is selected, and applies the emulator's
training preprocessing (including optional smoothing and continuum
normalisation) followed by the fitted extinction, Chebyshev correction, and
distance scale. It then adds the solid purple Sirocco line to the **Best-Fit
Spectrum Overlay**. Progress messages use the Sirocco cycle log when it is
available.

Each direct simulation receives a unique
`exports/quickfit_sirocco_<timestamp>_<unique>/` directory. Its `.pf`, native
and reduced `.spec`, setup log, run log, signal log, and other Sirocco sidecar
files remain inside that directory. The ordinary **Export .pf** button still
writes `quickfit_export_<timestamp>.pf` directly into `exports/`.

The Sirocco CPU slider, run button, runtime probe, and execution path are not
created in Hugging Face Space mode. File exports remain available there.

The overlay is tied to the exact MLE parameter vector. Running Quick Fit again
hides an older Sirocco line until the new solution is modelled.

## Troubleshooting

- **There is no orange band**: you loaded a single NN or grid-interpolation model, so there is no ensemble envelope.
- **Most ensemble sigma values are dashes**: only active fitted parameters receive ensemble spread values.
- **The `.pf` export fails**: the exporter template or grid-name reconstruction step failed.
- **Run Sirocco Model is red**: install Sirocco alongside Speculate, or ensure `sirocco` and `Setup_Sirocco_Dir` are on `PATH`.
- **The button turns red above one CPU**: install `mpirun`, or select one CPU.
- **The Sirocco controls are absent**: direct Sirocco execution is intentionally unavailable in Hugging Face Space mode.
- **The Sirocco line is absent after another fit**: the previous line belongs to the old MLE solution; run Sirocco again for the current fit.
