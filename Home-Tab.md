# Home Tab

Check which tools you can use and open a notebook from the left sidebar.

---

## Overview

If you and a colleague open Speculate and see different lists of tools, look at the banner on Home first. **Local Mode Active** means the full set is available. **HuggingFace Space Mode Active** explains why four of the names appear under **Locked Tools**. Home opens at `/`.

## Availability

| Mode | Links on Home |
| --- | --- |
| Local install | Home `/`, Model Downloader `/downloader`, Grid Inspector `/inspector`, Training Tool `/training`, Inference Tool `/inference`, Quick Fit `/quickfit`, Benchmark Suite `/benchmark` |
| HuggingFace Space | Home `/`, Grid Inspector `/inspector` and Quick Fit `/quickfit` |

## Workflow

1. Check the banner. On the Space, **Locked Tools** lists the four tools that require a local session.
2. If you have a spectrum to fit, open [[Quick Fit]] for an estimate or [[Inference Tool]] for a posterior. If you first want to see which lines change with viewing angle, open [[Grid Inspector]].
3. On a new local installation, a tool can open with an empty model list. Use [[Model Downloader]] to supply the model or grid you need. A missing file and a locked tool have different remedies.

The links below the tools open the Speculate and Sirocco repositories and documentation.

## Controls

- **HuggingFace Space Mode** is off by default and appears only on a local installation. Switch it on to preview the hosted Home sidebar and banner. This setting applies to Home. It does not change the server's routes.
- **System Resources** starts off in both modes. Switch it on to display CPU and RAM use. The default refresh interval is 10 seconds.

The switches in Grid Inspector and Quick Fit act independently of Home. Turning on Space mode in Grid Inspector retrieves data from the Hub. Turning it on in Quick Fit can download missing models to the local cache. Leave the Quick Fit switch off to train from a local grid.

## Outputs

The CPU bar shows utilisation. The RAM and GPU bars show how much memory is in use. For example, a nearly full GPU bar means little memory is available for a new calculation, even if the device is doing very little arithmetic. Compare the available memory with the estimates in [[Training Tool]]. GPU bars appear only for devices that respond to `nvidia-smi`.

## Troubleshooting

If the sidebar shows **Locked Tools**, turn off the local preview. If the switch is absent on your own machine, check whether the environment variable `SPACE_ID` is present. Even an empty value selects Space mode. On the Space, follow [[Installation]] to use the other tools locally.

## References

[[Home]] · [[Quick Start|Quick-Start]]
