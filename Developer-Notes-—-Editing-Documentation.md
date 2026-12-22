# Editing Documentation

Update a wiki page when a control, workflow, scientific assumption or output changes.

> ← Back to [[Developer Notes]]

---

## Overview

Start with the decision the reader has to make. Give the available options, explain how they affect the calculation and tell the reader which output to check.

The [Speculate code](https://github.com/sirocco-rt/speculate) and [wiki](https://github.com/sirocco-rt/speculate/wiki) have separate Git histories. Check the code on `main` and edit the Markdown in `speculate.wiki` on `master`.

## Availability

| Mode | What to check |
| --- | --- |
| Local install | The full sidebar, file locations, input requirements and local controls |
| HuggingFace Space | Home, Grid Inspector and pre-trained Quick Fit. Check what each notebook hides or changes. |

## Workflow

1. Check the current branch and working changes in both repositories. With sibling checkouts, the following commands show the branches and the Home notebook on `main` without changing the checked-out code.

   ```bash
   git -C speculate status --short --branch
   git -C speculate.wiki status --short --branch
   git -C speculate show main:speculate.py
   ```

2. Read the relevant notebook and the helpers it uses in `Speculate_addons/` and `Starfish/`. Check labels, defaults, allowed values, units, equations, filenames and differences between deployments.
3. Describe what the astronomer selects, what changes and how to read the result. Use short British English sentences. Mark unresolved details with `TODO(verify):` and state what needs checking.
4. Preview the page and follow its links. Review the changes with `git -C speculate.wiki diff` and check for new files with `git -C speculate.wiki status --short`.

### Check the decisions on the page

Follow the steps once as a new user. Then try to find one setting without rereading the page. Can you see all its options, its default and the effect of each choice? Put warnings before the affected action.

Use [[Quick Start]] for the first fit and shared input requirements. Explain model choices beside the selector and diagnostic checks beside the plot or table in the relevant notebook stage. Keep the sidebar in the same order as the Speculate tabs.

Check the meaning of a control wherever its label appears. **−2σ** and **+2σ** set search limits in Quick Fit and specify the width of a normal prior in Inference.

### Choose the form that best explains the subject

| What the reader needs | How to explain it | Related page |
| --- | --- | --- |
| To recognise an input | Give the column names, order, units and required fields. | [[Quick Start]] |
| To choose between similar alternatives | Give each choice its own row and state when to use it and what changes. | [[Developer Notes — Commit Conventions]] |
| To understand the geometry | Relate the physical description to the labels in a figure. | [[Grid Inspector — Available Grids]] |
| To interpret a result | Name the diagnostic, explain its limits and give the next check. | [[Quick Fit — Stage 4 Results & Export]] |

The Sirocco guides to [input files](https://sirocco-rt.readthedocs.io/en/latest/input/overview.html) and [evaluating a calculation](https://sirocco-rt.readthedocs.io/en/latest/output/evaluation.html) are useful examples. One starts with a file the reader can recognise. The other explains what would count as a successful calculation and why that depends on the proposed use.

### Figures

Use a graph only when it helps the reader interpret a physical relationship or choose a setting. Draw graphs in Matplotlib with the **SciencePlots** style. Apply the style before creating the figure.

```python
import matplotlib.pyplot as plt
import scienceplots

plt.style.use("science")
```

Label the axes with quantities and units. Give each curve a distinct line style and include a caption and alternative text.

Keep worked fits, residual plots and sample chains out of the guide. Explain how readers can inspect their own results and recognise a poorly constrained parameter.

## Controls

Use the same page order throughout the wiki. Start with one H1 title, a one-line summary and a horizontal rule. Follow with **Overview**, **Availability**, **Workflow**, **Controls**, **Outputs**, **Troubleshooting** and **References** as applicable. Include both deployment modes in the availability table.

For a child page, put a back link below the summary. Use hyphens for spaces in filenames and an em dash between parent and child. For example, `Developer-Notes-—-Editing-Documentation.md` links back with

```markdown
> ← Back to [[Developer Notes]]
```

## Outputs

Keep each page in its own Markdown file and figures in `images/`. Record the source data and plotting settings with the review. Update `_Sidebar.md` for a new or renamed page and link to it from its parent.

Keep the documentation disclaimer in `_Footer.md` up to date. Identify the release covered, how AI assisted the writing and review, and which guidance applies only to the development version.

## Troubleshooting

If a documented tool seems to be missing, check both the Home sidebar and the target notebook. The presence of `SPACE_ID` selects Space mode. A local preview switch affects the notebook where you set it.

## References

- [Speculate documentation guidance](https://github.com/sirocco-rt/speculate/blob/main/.github/agents/speculateAI.agent.md) in `.github/agents/speculateAI.agent.md`
- [[Home Tab]] · [[Developer Notes — Commit Conventions]] · [[Developer Notes — Adding New Grids]]
