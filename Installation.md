# Installation

How to install and run Speculate locally.

---

## Option A: Conda

This method automatically handles system dependencies (Git LFS) and NVIDIA drivers.

```bash
conda env create -f environment.yml
conda activate speculate_env
git lfs install && git lfs pull
```

## Option B: Standard Python (pip / uv)

If you are not using Conda, you must point to the NVIDIA server and handle LFS manually.

1. **Set up a virtual environment:**
   ```bash
   python -m venv speculate_env
   source speculate_env/bin/activate
   ```

2. **Install Python libraries:**
   ```bash
   pip install --extra-index-url https://pypi.nvidia.com -r requirements.txt
   ```

3. **Fetch assets (images/videos):**

   Ensure you have [git-lfs](https://git-lfs.github.com/) installed:
   ```bash
   git lfs version
   ```
   Then pull the assets:
   ```bash
   git lfs install && git lfs pull
   ```

> **Note:** LFS is not critical for functionality. It loads Speculate's image/video assets. If you can live without them, the environment with packages from `requirements.txt` is all you need.

## Running Speculate

### On HuggingFace Space (Lightweight Model Inference)

Visit: [https://huggingface.co/spaces/Sirocco-rt/Speculate](https://huggingface.co/spaces/Sirocco-rt/Speculate)

> The Space may go to sleep if unused for a while. Restart it when prompted.

### On a Local Machine (GPU Recommended)

```bash
cd speculate
source speculate_env/bin/activate  # or conda activate speculate_env
python run.py
```

Speculate doesn't require a GPU to run, but for larger models CPU computation time may be prohibitive.

### On a GPU HPC System (Training Models)

This requires port forwarding the interface to your local browser. As good practice, **don't run Speculate on login nodes** — use an interactive compute node.

_TODO: Add HPC-specific instructions._
