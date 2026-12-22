# Inference Tool — Stage 3 MLE

Find a starting solution for posterior sampling and compare independent optimisation runs.

> ← Back to [[Inference Tool]]

---

## Overview

**Run MLE** includes your priors. The optimiser seeks the lowest reported negative log likelihood (NLL). For equal spectral likelihoods it favours the higher prior density in the fitted coordinates. [[Quick Fit]] scores the spectrum alone within its bounds.

## Availability

| Mode | Access |
| --- | --- |
| Local install | Available with a loaded GP emulator and a spectrum. |
| HuggingFace Space | The Inference Tool is locked. |

## Workflow

1. Check the wavelength interval, the observation transform and the fixed parameters. Confirm any free distance in [[Inference Tool — Stage 2 Parameter Configuration]].
2. Choose the search method and budget, then click **Run MLE**. Expand **MLE Restart Best Fits** to compare the best NLL and parameter values across restarts.
3. Inspect the spectrum and residuals before continuing to [[Inference Tool — Stage 4 MCMC]].

## Controls

| Control | Setting |
| --- | --- |
| **Optimization Method** | CMA-ES by default. Alternatives are Nelder-Mead and L-BFGS-B. |
| **Max Iterations** | 10,000 per start, adjustable from 100 to 100,000 in steps of 100. CMA-ES uses this as an evaluation budget. The other methods use an iteration limit. |
| **Restarts** | 3 total starts, adjustable from 1 to 10. Later starts are uniform draws within the search bounds. |
| **Show ground-truth emulator spectrum** | Off initially. In validation, compare the emulator at the known inputs with the test simulation. |
| **Export to Parameter Playground** | Copy the fitted values to the Stage 2 sliders. |

### Choose a search method

| Situation | Method and trade-off |
| --- | --- |
| Several parameters vary together or different starts find different solutions | **CMA-ES** tests a population of candidates. Each generation uses several evaluations. |
| You want a derivative-free local search with few free parameters | **Nelder-Mead** moves a simplex through the allowed region. It can stall as the number of free parameters increases. |
| The objective varies smoothly around a candidate solution | **L-BFGS-B** estimates local gradients within bounds. Compare different starts to check for other minima. |

Increase **Restarts** to explore more starting points. Increase **Max Iterations** if individual searches need more work. Compare the fitted values as well as the lowest score. Similar NLLs for different solutions are a reason to check which parameters trade off against each other.

All three methods use bounded searches. The first Nelder-Mead simplex spans the central 90% of uniform ranges and ±2σ for normal priors, with equivalent quantiles for distance. Later starts use the optimiser's own simplex. With every parameter fixed, the tool evaluates the model once.

### Can the optimum fall outside the entered interval?

Check the prior type in [[Inference Tool — Stage 2 Parameter Configuration]]. A uniform prior sets hard limits. For a normal prior, **−2σ** and **+2σ** specify the width. The search can extend beyond those entries within the optimiser bounds and the trained grid. In [[Quick Fit]], the same fields set hard limits.

Compare the parameter columns in **MLE Restart Best Fits**. If several solutions have similar scores, check whether changes in inclination compensate for changes in wind parameters. The sampler starts around the solution with the lowest NLL.

### Validation spectra

For a test spectrum, enable **Show ground-truth emulator spectrum**. In 0.6.0 the overlay can fail for [[CV boundary-layer models|Grid-Inspector-—-Available-Grids]] with axis 7 or 8. Disregard Δ for those axes.

When the reference inputs are valid, make three comparisons.

| Compare | What you learn |
| --- | --- |
| Test spectrum and emulator at the known inputs | How closely the emulator reproduces this independent Sirocco calculation |
| Test spectrum and emulator at the optimum | How well a search within the chosen limits can fit the test spectrum |
| The two sets of parameters | Whether a closer spectral match came at the expense of recovering the original inputs |

The ground-truth **emulator** curve is itself a prediction. The test spectrum is the independent simulation.

### Reading the score

For data minus model residuals $r$, covariance $C$ and prior density $p(\theta)$, the displayed objective omits a constant for a fixed number of pixels.

$$
\mathrm{NLL}=\tfrac12\left(\ln\det C+r^\mathsf{T}C^{-1}r\right)-\ln p(\theta).
$$

The quadratic term measures the discrepancy in the spectrum, allowing for correlations. The determinant also changes as the covariance changes. This matters because the optimiser can vary the covariance amplitude. Simply increasing the permitted scatter has a cost in the likelihood.

The covariance includes measurement errors, propagated emulator uncertainty, global correlated residuals, any accepted local kernels and numerical jitter. Compare scores for the same pixels, transformations and priors. Proposals outside the training grid receive a penalty.

Uniform limits set the search bounds. Normal priors use ±4σ, with the corresponding transformed quantiles for distance. The GP log amplitude uses −3.2σ and +1.6σ from its centre, or −8 and +4 at the default width. These finite search limits do not replace the priors used for sampling.

### Local covariance

For observations, the optional Stage 2 setting first fits without local kernels. It looks for residual features above 4σ using the full covariance diagonal. Neighbouring same-sign residuals above 2σ can join the region. Accepted kernels add variance towards a 3σ target and stay fixed during the second fit and sampling. With no accepted kernels the first fit stands.

## Outputs

When there are more than ten recorded evaluations, the **Convergence** plot includes the NLL history and the running minimum. A sequence of poor trial values can coexist with an improving best solution. Check the minimum as well as the individual evaluations.

### Does the model reproduce the line?

The residual panel shows data minus model. A positive residual means the model predicts too little flux. The ±1σ, ±2σ and ±3σ bands use the diagonal of the total covariance at each wavelength. The NLL also accounts for correlations between pixels.

Hover over a line to compare the contributions from the observation, emulator, global GP and local kernels. If the band widens around the feature you want to measure, compare the profile and parameters with local kernels switched off and on. A wider band can bring a residual inside 1σ even when the line shape has hardly changed.

## Troubleshooting

If the best fit lies at a limit, compare the prior bounds with the training range. A wider prior cannot extend the emulator. If your runs find distinct optima, the Stage 4 walkers will start around just one solution.

If the GP warning appears, check whether its variance exceeds ten times the mean squared residual or whether its log amplitude or log length is near the upper bound. Use the restart table to see which starts reached the limit. Inspect the residuals of the selected fit at the lines of interest.

## References

[[Inference Tool — Stage 1 Setup & Data Loading]] · [[Inference Tool — Stage 4 MCMC]] · [[Inference Tool — Export Results]]
