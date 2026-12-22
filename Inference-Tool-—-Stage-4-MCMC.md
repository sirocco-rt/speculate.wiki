# Inference Tool — Stage 4 MCMC

Sample the posterior and check how well the walkers explore the allowed parameter ranges.

> ← Back to [[Inference Tool]]

---

## Overview

Markov chain Monte Carlo (MCMC) explores combinations of parameters compatible with the data and priors. Walkers start around the Stage 3 solution. Each row of the sample describes one complete model, so its disc rate and wind fraction belong together.

The sampler keeps the Stage 3 priors and covariance, including fixed local kernels. It rejects proposals outside the emulator grid.

## Availability

| Mode | Access |
| --- | --- |
| Local install | Run Stage 3 first. |
| HuggingFace Space | The Inference Tool is locked. |

## Workflow

1. Review **Active Parameters**. Under **Freeze Parameters for MCMC**, tick any that should stay at their fitted values. All these boxes start unticked.
2. Save any results you need. The next run replaces the previous samples and clears the Sirocco overlay. Set the sampler controls and click **Run MCMC**.
3. Compare the full and retained traces. Check the autocorrelation times, uncertainty intervals and correlations before using the summary spectrum.

## Controls

| Control | Default | Allowed input |
| --- | ---: | --- |
| **Walkers** | 64 | From 8, step 4 |
| **Steps** per walker | 2,500 | From 100, step 100 |
| **Min Burn-in (floor)** | 500 | From 0, step 50 |

**Walkers** sets how many positions the ensemble explores at each step. **Steps** sets how far each walker runs. If the traces keep drifting, more walkers alone will not lengthen them. Increasing the burn-in floor throws away more of the start of the run. It cannot generate more samples.

Leave a parameter free if its uncertainty should carry through to the other estimates. Freezing it conditions the posterior on one fitted value. A parameter fixed in Stage 2 is absent from **Active Parameters**. To sample it, free it there and repeat **Run MLE**.

Initial walker positions are drawn around the fitted point within the prior support. The spread is 15% of the width for uniform priors and one standard deviation for normal priors. For distance it is half the central 68.27% interval in log flux scale. The sampler mixes differential evolution (80%) and differential evolution snooker proposals (20%).

### Burn-in, thinning and the number of saved rows

**Burn-in** discards early steps that may still reflect the starting point. **Thinning** keeps a subset of later steps. At the defaults, 64 walkers taking 2,500 steps give 160,000 positions. Discarding 500 steps and keeping every later step would leave 128,000.

Check **Burn-in used**, **Thinning** and **Autocorrelation times** under **Burnt MCMC Chains (Post Burn-in)**. A long autocorrelation time means more steps are needed to explore that parameter.

For positive autocorrelation times $\tau_k$ in steps, the requested discard count $b$ and thinning interval $s$ are

$$
b=\max(b_{\rm floor},\lfloor 2\max_k\tau_k\rfloor),\qquad
s=\max(1,\lfloor 0.3\min_k\tau_k\rfloor).
$$

If estimation fails or returns a zero or NaN, the manual floor applies and $s=1$. If the discard count reaches or exceeds the chain length, the tool discards half the steps, rounded down. **Effective samples** here counts retained steps times walkers. Use the ArviZ diagnostics to assess the effective sample size after correlations.

### Read the diagnostics

1. Compare **Raw MCMC Chains (Full)** with **Burnt MCMC Chains (Post Burn-in)**. Check for drift in the retained section, long periods at the same value and groups of walkers that stay apart. The walkers interact, so they do not represent independent runs.
2. Open **Arviz Summary Statistics**. Posterior standard deviation describes spread in the sampled parameter. Monte Carlo standard error describes how precisely this run estimates the chosen centre. If the latter is large for the precision you need, increase **Steps** and compare another run.
3. Open **Posterior Distributions** and the **Corner Plot**. The diagonal panels show one parameter each. A tilted cloud of points below the diagonal indicates that two parameters vary together. Compare automatic and prior ranges to spot a distribution cut short by a model limit.

## Outputs

### When can I quote an interval?

Check that the retained traces cover the same region and that the run spans many autocorrelation times for the slowest parameter. Compare the interval with the prior and the model limits. If the distribution is still rising at a grid boundary, report that limit. More steps cannot extend the grid.

For a derived quantity such as the CV wind mass-loss rate, combine the disc rate and wind fraction **within each draw**. This preserves their correlation. [[Inference Tool — Export Results]] gives the conversion from the logarithmic disc coordinate.

### Which spectrum am I looking at?

- **Report posterior medians** is the default. Use the median for the 50th percentile or the mean for the arithmetic average in the displayed coordinate. Switch to **Report posterior means** to change the table, markers, model, playground and export summary without resampling. Distances are summarised in pc. Logarithmic axes stay logarithmic.
- The table gives the centre, posterior standard deviation and 16th and 84th percentiles. The two percentile values are interval endpoints. They need not lie equally far from the median. The highest-density interval in the ArviZ summary can differ from them. For validation, Δ/SD is the selected centre minus truth, divided by the posterior standard deviation. In 0.6.0 disregard Δ/SD for [[CV boundary-layer axes 7 and 8|Grid-Inspector-—-Available-Grids]].
- **Posterior (Auto Range)** shows the draws. **Full Prior Range** uses finite plotting limits for unbounded priors. When available, **Marginalised** views hide the tilt and two GP terms. The percentile limits remain the same when you switch centre.
- The spectrum uses one vector of individual parameter centres. For separated peaks, this vector can fall between peaks. Compare its spectrum with the Stage 3 solution and inspect the joint draws before adopting it. **Export to Parameter Playground** copies this point to Stage 2. A Sirocco comparison appears only when it matches the current run and summary.

## Troubleshooting

If autocorrelation times are unavailable, the fallback discard count says nothing about convergence. Increase **Steps** and inspect the new traces. If different groups of walkers remain apart, compare the Stage 3 solutions and check whether the posterior has separate peaks.

## References

[[Inference Tool — Stage 3 MLE]] · [[Inference Tool — Export Results]]
