# Installation

Set up Python 3.12 for local analysis or open the Speculate Space in a browser.

---

## Overview

Start on the Space to inspect spectra or try Quick Fit. Install locally to train an emulator, sample a posterior or run benchmarks. A CPU is sufficient to launch the app. A GPU is recommended for larger models. Sirocco is a separate installation, needed for new simulations.

## Availability

| Mode | What you need |
| --- | --- |
| Local install | A copy of the repository and a Conda or uv environment. All tools are available. |
| HuggingFace Space | Open [Sirocco-rt](https://huggingface.co/Sirocco-rt) and select the Speculate Space for Home, Grid Inspector and pre-trained Quick Fit. |

## Workflow

### Get the application

If you already have a checkout, change to the directory containing `run.py` and `requirements.txt`. Otherwise, from the directory where you want to keep the software, run

```bash
git clone https://github.com/sirocco-rt/speculate.git
cd speculate
```

Choose one of the two routes below. Both install the same Python requirements. Conda includes Git LFS in the environment. With uv, install Git LFS separately if you want the images and videos.

### Conda

In the repository directory, run

```bash
conda env create -f environment.yml
conda activate speculate_env
```

The environment includes Git LFS and uses pip to install the packages in `requirements.txt` with the NVIDIA package index. The environment file does not specify a system GPU driver.

### uv

Install [uv](https://docs.astral.sh/uv/getting-started/installation/) and, for the media files, [Git LFS](https://git-lfs.com). In the repository directory, run

```bash
uv venv speculate_env --python 3.12
source speculate_env/bin/activate
uv pip install --extra-index-url https://pypi.nvidia.com -r requirements.txt
```

### Media and launch

For either installation, fetch the optional images and videos with

```bash
git lfs install && git lfs pull
```

The server listens on all network interfaces (`0.0.0.0`). Other machines may be able to reach the port if your network allows it. On a cluster, use a compute node and follow your site's port-forwarding instructions.

With the environment active, start Speculate with

```bash
python run.py
```

### The next time you run Speculate

You only need to create the environment once. Return to the repository directory, activate the environment you created, then run `python run.py` again.

| How you installed it | Command to reactivate it |
| --- | --- |
| Conda | `conda activate speculate_env` |
| uv, in a Bash shell | `source speculate_env/bin/activate` |

## Controls

The default port is `8080`. If it is busy, the launcher makes one random choice from `8000` to `8799` without checking that port. An explicit port takes precedence.

```bash
python run.py --port 7860
```

## Outputs

For a local run on the default port you should see

```text
Starting Speculate on http://localhost:8080
Browser will open automatically...
```

Use the address printed in **your** terminal if the port differs. Check for **Local Mode Active** on the [[Home Tab]]. On a remote node, the browser on your own machine needs the forwarded port.

For a first fit, choose **Specific model** in [[Model Downloader]]. To run a simulation, check the [[Sirocco requirements|Benchmark-Suite-—-Tier-3-Observational-Spectra]].

### How much data do I need?

For a pre-trained model, download the required model file only. To train locally, extract the spectra for the grid you plan to use. Before training or loading a Gaussian-process emulator, check the memory estimate in [[Training Tool]] or [[Inference Tool — Stage 1 Setup & Data Loading]]. The model file size alone cannot tell you how much memory the calculation will need.

### Where are my files?

| Directory under the Speculate root | Contents |
| --- | --- |
| `sirocco_grids/` | Extracted spectra and lookup tables |
| `Grid-Emulator_Files/` | Processed grids and trained models |
| `observation_files/` | Demonstrations and validated uploads |
| `exports/` | Quick Fit exports and the default Inference output |
| `benchmark_results/` | Benchmark reports and checkpoints |

## Troubleshooting

- If the selected port is busy, run again with an unused port.
- If images are missing, check `git lfs version` and repeat the media step.
- If installation fails on `cuml-cu12`, check that the NVIDIA index is included. This dependency is listed only for Linux.
- If the Space has gone to sleep, restart it when prompted.

## References

[[Quick Start|Quick-Start]] · [Installation instructions](https://github.com/sirocco-rt/speculate/blob/main/README.md)
