# Benchmark Suite — Tier 3 Observational Spectra

Compare observations with the fitted emulator and a Sirocco calculation at the same parameter values.

> ← Back to [[Benchmark Suite]]

---

## Overview

Tier 3 fits each observation with a GP emulator, samples the posterior and runs Sirocco at the individual parameter medians for one observer. Compare both predictions with the observed spectrum.

A match between Sirocco and the emulator tests the prediction at that point. To check how often the fit recovers known parameters, use [[Benchmark Suite — Tier 2 Parameter Recovery]].

## Availability

| Mode | Access |
| --- | --- |
| Local install | Requires a GP emulator, observation files and a working Sirocco installation. |
| HuggingFace Space | The Benchmark Suite is locked. |

## Workflow

**Check the errors before running.** If the entire **ERROR** column is absent, Tier 3 estimates uncertainties at 5% of the continuum. If present, it reads the supplied values directly. A zero or negative uncertainty can receive a floor of 10⁻³⁰ and give one pixel enormous weight. Omit flagged rows from your input copy.

1. Choose **Emulator** and **Tier 3**. Select one or more **Observations (Tier 3)** from `observation_files/`. Use [[Grid Inspector]] or either fitting tool to upload files. CV and AGN demonstrations are filtered by family.
2. Set **Flux Transform** to **linear** (default), **log** or **continuum-normalised**. In 0.6.0 this also affects model extinction and scaling. For log models, choose **log** and supply linear fluxes. See **File format** in [[Quick Start]].
3. Set **Tier 3 Fitting Wavelength Range (Å)** in 1 Å steps, retaining at least two pixels. **Tier 3 starts at the full emulator range.** Quick Fit and Inference trim 10 Å at each end. Match the pixels before comparing results.
4. Check each target's flux scale and inclination, the freeze controls and Sirocco status. Click **Run Benchmark**.
5. Use **Observation index** to inspect each target's spectra, posterior and residuals.

## Controls

### Flux calibration in the development version

Open **Tier 3 flux scale** and choose **Absolute** or **Relative** for each observation. You can fit one CV with its measured distance and another with a free **Relative amplitude** in the same batch. The amplitude has a log-uniform prior between the limits you enter. The inclination prior still applies.

For a continuum-normalised model the distance fields and both **Flux scale** freeze boxes are greyed out. Both stages keep the multiplier at 1. **Flux Transform (Tier 3)** applies to the whole batch. Run already divided spectra with **linear** and original spectra with **continuum-normalised** in separate batches.

### Priors in 0.6.0

Open **Tier 3 Distance Priors**. Enter a positive **Mean (pc)** and **σ (pc)** for each target. These specify a normal distribution restricted to positive distances. An unrecognised filename starts at 100 ± 5 pc. All five AGN composites use 100 ± 0.01 pc as a reference. See [[Inference Tool — Stage 2 Parameter Configuration]] for all ten demonstration values and the conversion to log flux scale.

**Tier 3 Inclination Priors** appears for recognised demonstrations. For a normal prior use **Mean (deg)** inside the emulator range and positive **σ (deg)**. For a uniform prior set **Min (deg)** and **Max (deg)** between 0° and 90° and **Start (deg)** within them. The interval must overlap the trained range. The fit uses the intersection. Other observations use the emulator range. Fixed-angle models retain their viewing angle.

### Match the prior controls to the data

- The bundled AGN composites retain their continuum slopes. To fit the slope and lines together in the development version, choose **Relative** and match **Flux Transform (Tier 3)** to the linear or log emulator. A fitted distance has no physical meaning for these composites.
- To compare line profiles alone, use a continuum-normalised emulator and the **continuum-normalised** transform for the bundled composites. In 0.6.0, use 100 pc and freeze distance in both columns of **Tier 3 Freeze Controls** to hold the multiplier at unity.
- For a calibrated observation with a measured distance, enter **Mean (pc)** and the **one-standard-deviation** error. Inference Stage 2 instead takes two endpoints at ±2σ.
- The freeze selections, wavelength interval and transform apply to all targets. Use separate runs if these differ. Leave the MCMC box clear to propagate a parameter's uncertainty.

### Why are there two freeze columns?

The first column controls the optimiser. The second controls the sampler. For a distance measurement, decide whether to allow the optimiser to adjust the distance and whether to propagate its uncertainty through the posterior.

| Freeze for MLE | Freeze for MCMC | What the result means |
| --- | --- | --- |
| No | No | Both stages allow the distance to vary under the measurement prior. |
| Yes | No | The optimiser holds the distance at the value entered for each target. The sampler then explores distance as well as the other free parameters. |
| No | Yes | The optimiser estimates the distance. Posterior intervals for the other parameters are conditional on that fitted value. |
| Yes | Yes | The distance stays at the entered value throughout. Uncertainty in distance is excluded from the posterior. |

Each target uses its own starting distance.

### Fit and simulation

| Control | Default and effect |
| --- | --- |
| **MLE restarts (Tier 2/3)** | 5, adjustable from 1 to 10. Each Tier 3 CMA-ES start has a budget of 20,000 evaluations. |
| **MCMC steps (Tier 2/3)** | 5,000 per walker, adjustable from 100 to 10,000 in steps of 100. The viewer uses 64 walkers. |
| **Tier 3 Freeze Controls** | All parameters start free. MLE boxes fix initial values. MCMC boxes fix post-MLE values. The two sets apply to all selected observations. |
| **Enable fixed local covariance kernels (adds 1 MLE pre-fit)** | Off. The pre-fit searches for residuals above 4σ using the full covariance diagonal. If kernels are accepted, their variance targets 3σ and the fit repeats with the kernels fixed. |
| **Sirocco CPUs (Tier 3)** | Half the detected CPU count rounded down, at least one. The maximum is the detected count. |

The burn-in floor is 500 steps. With valid autocorrelation times the discard count is $\max(500,\lceil2\tau_{\max}\rceil)$. If this would exhaust the chain, half the steps are discarded, rounded down. Check the diagnostic flags as in Tier 2.

## Outputs

- **Reduced χ²** compares each summary spectrum with the observed flux using observational errors and $\max(1,N-p)$ degrees of freedom for $N$ fitted pixels and $p$ sampled parameters. Sirocco scores require a matching simulation.
- **PPC coverage** (posterior predictive check) is the fraction of observed pixels within the pointwise 2.5th–97.5th percentile envelope of model fluxes from up to 100 retained draws. This envelope includes parameter variation without additional draws of measurement noise.
- The **fractional RMSE** between emulator and Sirocco is the root mean square of their flux difference divided pixel by pixel by $\max(|F_{\rm obs}|,10^{-30})$.
- Switch between posterior medians and means to inspect the saved model predictions. **Export mean .pf** or **Export median .pf** writes under the corresponding `mean/` or `median/` directory. **Run Sirocco for posterior mean** or **Run Sirocco for posterior median** requests a new simulation. Changing the summary hides an unmatched simulation. Use **Save report with selected summary** to preserve a new comparison.
- **Export Cornerplot Data** writes `exports/benchmark_tier3_cornerplots_<timestamp>/`. **Posterior (Auto Range)** shows all sampled parameters. **Marginalised (Auto Range)** hides the tilt and GP terms when present.

### What should I keep?

For a fresh run the report and its supporting files have the following layout. Here `<target>` is the observation stem with punctuation such as the colon replaced by an underscore.

```text
benchmark_results/
    benchmark_report_live_<timestamp>.json
exports/
    benchmark_report_live_<timestamp>/
        <target>/
            tier3_<target>.pf
            tier3_<target>_posterior.npz
            tier3_<target>_plot_data.npz
            tier3_<target>_summary.json
            setup_sirocco_dir.log
            sirocco_run.log
            reduced_spec/
```

The observation directory also contains the native Sirocco output. Keep it with the report. The posterior file supplies the chains for that target and the plot data file supplies the spectra. If a run resumed after an interruption, follow the paths recorded in the report, as the supporting files can be in an earlier run directory.

### Interpret the comparison

Compare all three spectra over their shared wavelengths. If the emulator and Sirocco agree but both miss a line, check the observation and model assumptions before changing the interpolation. If they disagree with each other, check the exported physical parameters, viewing angle and preprocessing at this point. A single simulated spectrum tests one parameter combination.

Check the Sirocco calculation itself as well. The **Converged** entry in the benchmark concerns the MCMC sampler. Sirocco has its own checks on the state of the gas, described in [Evaluating a Sirocco calculation](https://sirocco-rt.readthedocs.io/en/latest/output/evaluation.html).

The reduced χ² values use the data errors. The inference likelihood also uses covariance. A large fractional RMSE can come from a small denominator in a deep absorption trough. Inspect the actual fluxes there. The **PPC coverage** denominator counts pixels, whereas Tier 2 counts test cases for each parameter.

## Troubleshooting

- If the runtime check fails, check `sirocco`, `Setup_Sirocco_Dir` and, for multiple CPUs, `mpirun`. Speculate also checks `SIROCCO`, a sibling `sirocco/` checkout and `~/sirocco`.
- After interruption, repeat the same settings. A matching `benchmark_results/benchmark_partial_tier3_<emulator>_<hash>.jsonl` allows completed observations to be reused if their posterior and plot data files still exist. The match includes the input paths, priors, transform, wavelength interval, freeze choices, sampler settings, restarts, CPU count and local covariance option. Check the paths in the report for a resumed run.

## References

[[Quick Start|Quick-Start]] · [[Inference Tool — Export Results]] · [[Benchmark Suite — Tier 1 Grid Reconstruction]]
