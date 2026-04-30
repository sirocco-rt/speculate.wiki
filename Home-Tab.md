# Home Tab

The landing tab inside the Speculate app: confirms which deployment is running and routes to the rest of the suite.

---

## Overview

The Home tab is the first page shown when Speculate launches. Its job is
twofold: it presents a short orientation to each tool in the suite, and
it acts as the router (via the left sidebar) between every notebook in
the app. Whether the full sidebar is exposed depends on the deployment
mode — the hosted HuggingFace Space deliberately restricts the visible
tools, while a local install exposes everything.

A mode callout at the top of the page makes the deployment explicit:
**Local Mode Active** indicates the full tool suite, **HuggingFace Space
Mode Active** indicates the restricted hosted layout (and is also shown
when a local install is simulating hosted routing for development).

## Availability

| Mode | Sidebar routes |
|------|----------------|
| **Local install** | `/`, `/downloader`, `/inspector`, `/training`, `/inference`, `/quickfit`, `/benchmark` |
| **HuggingFace Space** | `/`, `/inspector`, `/quickfit` |

Local installs additionally expose a **HuggingFace Space Mode** dev
switch (to simulate hosted routing) and a **System Resources** switch
(CPU, GPU, and memory bars).

## What The Page Shows

- A short description of each notebook in the suite.
- A mode callout: **Local Mode Active** or **HuggingFace Space Mode
  Active**.
- A note explaining that only lightweight tools should be used on the
  hosted Space.

## Sidebar Structure

The sidebar starts with the active **Speculate tools** routes, then
links out to the Speculate and Sirocco repositories and wikis. In hosted
mode, locked tools remain visible as unavailable text so users can see
which workflows require a local install.

## Hosted-Mode Restrictions

The hosted Space is deliberately constrained by available CPU, GPU, and
memory:

- **Grid Inspector** streams or reads spectra for inspection.
- **Quick Fit** supports lightweight pretrained-model inference only.
- **Model Downloader**, **Training Tool**, **Inference Tool**, and
  **Benchmark Suite** are locked.

## Troubleshooting

- **A tool is missing from the sidebar.** You are in hosted mode, or
  local development mode is simulating hosted routing.
- **You need training or benchmarking.** Switch back to local mode or
  use a local install.
- **Only documentation and repository links are visible.** Confirm the
  app finished loading and the sidebar is expanded.

## References

- `app.py` and `speculate_runtime.py` — routing and deployment-mode
  logic.
- [[Installation]] — how to start a local install.
- [[Quick Start|Quick-Start]] — first session walkthrough.

