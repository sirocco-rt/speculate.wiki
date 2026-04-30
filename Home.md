# Welcome to Speculate's Wiki Documentation!

<img width="500" height="100" alt="Speculate_logo2" src="https://github.com/user-attachments/assets/dcd8712a-4e22-437c-993b-2ddebad4e6f0" />

***

> **Speculate** is a marimo notebook suite that accelerates parameter inference on disc-wind outflow spectra computed with [Sirocco](https://github.com/sirocco-rt). It pairs a Gaussian-process spectral emulator with a full MLE-and-MCMC inference workflow, plus a lightweight neural-network alternative for quick-look fits.

## Getting Started

If this is your first time using Speculate, work through these pages in order:

1. **[[Installation]]** — Local environment setup with Conda or pip.
2. **[[Quick Start|Quick-Start]]** — The shortest path from a working install to a fitted spectrum.
3. **[[Home Tab]]** — The landing page that exposes the rest of the suite.

The shared **[[Troubleshooting, FAQ, and Glossary|Troubleshooting-FAQ-Glossary]]**
page collects cross-cutting notes that do not belong to a single tool.

## Deployment Modes

Speculate is designed to run both locally and as a public HuggingFace Space.
The two deployments expose different sets of tools, deliberately:

| Mode | Tools exposed | Intended use |
|------|---------------|--------------|
| **Local install** | Home, Model Downloader, Grid Inspector, Training Tool, Inference Tool, Quick Fit, Benchmark Suite | Full workflow: downloads, GP training, MCMC inference, and benchmarking |
| **[HuggingFace Space](https://huggingface.co/Sirocco-rt)** | Home, Grid Inspector, Quick Fit | Lightweight browsing of grids and pretrained quick-look fitting |

The hosted Space cannot train new emulators, run MCMC, or execute the
benchmark suite. Use a local install if you need any of those workflows.

## Tools

- **[[Home Tab]]** — Landing page and tool navigation.
- **[[Model Downloader]]** — Download Sirocco spectral grids and pre-trained emulator models from HuggingFace.
- **[[Grid Inspector]]** — Browse raw Sirocco spectra and overlay observations.
- **[[Training Tool]]** — Train PCA + Gaussian-process emulators.
- **[[Inference Tool]]** — Fit a trained emulator to a spectrum with MLE and MCMC.
- **[[Quick Fit]]** — Train or load a lightweight surrogate, then fit by χ².
- **[[Benchmark Suite]]** — Tier 1 / 2 / 3 emulator quality reports.

## Development

- **[[Developer Notes]]** — Contributing conventions and wiki maintenance.
  - [[Developer Notes — Commit Conventions|Developer-Notes-—-Commit-Conventions]]
  - [[Developer Notes — Editing Documentation|Developer-Notes-—-Editing-Documentation]]