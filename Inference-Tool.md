# Inference Tool

Infer outflow parameters from an observed or test-grid spectrum using a trained emulator.

---

The Inference Tool fits a trained spectral emulator to data via Maximum Likelihood Estimation (MLE) followed by Markov Chain Monte Carlo (MCMC) posterior exploration. The workflow proceeds through four stages, plus an export step:

1. **Stage 1 — Setup & Data Loading** — Select a grid, emulator, and observational or test-grid spectrum.
2. **Stage 2 — Parameter Configuration** — Set prior distributions, fix/free toggles, and explore nuisance parameters with the interactive playground.
3. **Stage 3 — MLE** — Nelder-Mead simplex optimisation over the negative log-likelihood to find the best-fit point.
4. **Stage 4 — MCMC** — emcee ensemble sampler for full posterior exploration and uncertainty quantification.
5. **Export** — Write Sirocco `.pf` templates and posterior CSV files.

### Sub-pages

- **[[Inference Tool — Stage 1 Setup & Data Loading]]** — Grid/emulator selection, observation upload, test-grid validation mode, wavelength windowing
- **[[Inference Tool — Stage 2 Parameter Configuration]]** — Prior bounds, fixed/free toggles, nuisance parameter playground
- **[[Inference Tool — Stage 3 MLE]]** — Nelder-Mead optimisation, initial simplex construction, log_scale bootstrapping, convergence diagnostics
- **[[Inference Tool — Stage 4 MCMC]]** — emcee sampling, autocorrelation, burn-in, corner plots, ArviZ diagnostics
- **[[Inference Tool — Export Results]]** — `.pf` template and posterior CSV export
