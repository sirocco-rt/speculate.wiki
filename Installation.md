# Installation

Install Speculate locally for the full workflow, or use the hosted HuggingFace Space for lightweight browsing and quick-look fitting.

---

## Overview

Speculate is a Python package distributed alongside the
[Sirocco](https://github.com/sirocco-rt) repository. A local installation gives
you every tool — downloads, GP training, MCMC inference, Quick Fit, and the
benchmark suite. The hosted Space at
[`huggingface.co/spaces/Sirocco-rt/Speculate`](https://huggingface.co/spaces/Sirocco-rt/Speculate)
deliberately exposes only the [[Home Tab]], [[Grid Inspector]], and
[[Quick Fit]]. Pick the deployment that matches the work you intend to do.

A GPU is **not** required, but neural-network training in [[Quick Fit]] and
GP training in the [[Training Tool]] become noticeably faster with one.

## Local Installation

### Option A — Conda (recommended)

Conda resolves system-level dependencies, including Git LFS and CUDA
drivers, in a single step:

```bash
conda env create -f environment.yml
conda activate speculate_env
git lfs install && git lfs pull
```

### Option B — Standard Python (pip / uv)

Use this path if you prefer a plain virtualenv or are managing CUDA yourself:

1. Create and activate the environment:

   ```bash
   python -m venv speculate_env
   source speculate_env/bin/activate
   ```

2. Install Python dependencies (the NVIDIA index supplies CUDA wheels):

   ```bash
   pip install --extra-index-url https://pypi.nvidia.com -r requirements.txt
   ```

3. Pull large assets via [Git LFS](https://git-lfs.github.com/):

   ```bash
   git lfs version
   git lfs install && git lfs pull
   ```

> Git LFS only ships image and video assets. Speculate is fully functional
> without them; the UI simply renders without inline graphics.

## Launching The Local App

From the repository root:

```bash
source speculate_env/bin/activate     # or: conda activate speculate_env
python run.py
```

`run.py` starts a marimo server on port `8080` and opens your browser
automatically. If the default port is occupied it falls back to a random
free port in the range `8000`–`8800`. To pin a specific port (useful when
port-forwarding from a remote host):

```bash
python run.py --port 7860
```

The Home tab confirms which deployment is running. **Local Mode Active**
indicates the full sidebar; otherwise see the [[Home Tab]] page.

## Running On A Remote GPU Or HPC

Speculate does not ship cluster-specific launch scripts. The generic
workflow is:

1. Request an interactive compute session on the cluster.
2. Activate the Speculate environment on the remote host.
3. Launch with a fixed port, e.g. `python run.py --port 7860`.
4. Port-forward that port from the remote host to your local browser
   (typically with `ssh -L 7860:localhost:7860 user@host`).

Scheduler commands and SSH options are site-specific; consult your local
HPC documentation for the exact incantations.

## Hosted Quick-Look Deployment

The HuggingFace Space at
[`huggingface.co/spaces/Sirocco-rt/Speculate`](https://huggingface.co/spaces/Sirocco-rt/Speculate)
runs Speculate in a restricted, low-resource mode. Only the [[Home Tab]],
[[Grid Inspector]], and [[Quick Fit]] tabs are reachable. The Space sleeps
after periods of inactivity and may take a moment to restart on first
request.

Use the Space when you want a published grid browse or a pretrained χ² fit
without installing anything; switch to a local install for any other
workflow.

## Troubleshooting

- **Port 8080 is already in use.** `run.py` will pick a random free port
  in `8000`–`8800`. Pass `--port` to choose explicitly.
- **The UI is missing graphics.** Git LFS assets were not pulled. Run
  `git lfs install && git lfs pull` from the repository root.
- **Hosted Space is missing tools.** Expected. Use a local install for
  the [[Model Downloader]], [[Training Tool]], [[Inference Tool]], or
  [[Benchmark Suite]].
- **CUDA wheels failed to install.** Re-run `pip install` with the
  `--extra-index-url https://pypi.nvidia.com` flag, or use the Conda
  path which manages CUDA automatically.

## References

- `run.py` — launch script and port-fallback logic.
- `environment.yml` / `requirements.txt` — dependency specifications.
- [[Quick Start|Quick-Start]] — first session walkthrough after install.

