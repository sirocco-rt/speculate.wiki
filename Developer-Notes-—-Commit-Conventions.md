# Commit Conventions

Write a commit message that tells the next reader what changed and lets Speculate determine the release version.

> ← Back to [[Developer Notes]]

---

## Overview

Choose the type by asking what changed for the reader or observer. Adding a new spectrum format is a `feat`. Correcting how Speculate reads the header is a `fix`. Explaining the format in the manual is `docs`.

Python Semantic Release uses the type to determine the version change. Use the rest of the subject to say what someone repeating an analysis needs to know.

## Availability

| Mode | Where the change takes effect |
| --- | --- |
| Local install | Write the commit in the repository you changed. The application and the wiki have separate histories. |
| HuggingFace Space | The Space receives a copy of the application through a GitHub workflow. A wiki commit updates documentation independently of the application release. |

## Workflow

Start with a subject such as

```text
fix(inference): keep the first data row when a spectrum has no header
```

Here `fix` tells us that existing behaviour was wrong, `inference` narrows down where to look, and the description says exactly what the observer would have noticed. The scope in parentheses is optional. A subject such as `docs: explain the observation file format` is equally valid.

### Choosing a commit type

The examples below illustrate how to write a subject. The version column gives the effect of an ordinary, non-breaking commit on its own in the **code repository**.

| Type | Version change | When to use it | Example subject |
| --- | --- | --- | --- |
| `feat` | **Minor** | Users can do something new. | `feat(quick): fit a spectrum from the test grid` |
| `fix` | **Patch** | An existing feature gave an incorrect result or failed. | `fix(inference): use the selected posterior median in the spectrum plot` |
| `perf` | **Patch** | The same calculation runs faster or needs less memory. | `perf(inference): reuse the GP factors between likelihood evaluations` |
| `docs` | None | Only the instructions or explanation changed. | `docs: explain how to install Speculate with uv` |
| `chore` | None | Routine project maintenance, such as updating dependencies. | `chore: update the Python requirements` |
| `ci` | None | A check or deployment job on GitHub changed. | `ci: check large files in pull requests to main` |
| `refactor` | None | You reorganised the code while preserving its behaviour. | `refactor(grid): share the inclination lookup between notebooks` |
| `style` | None | Only formatting or whitespace changed. | `style: tidy the indentation of the Home sidebar` |
| `test` | None | You added or changed tests without changing the application. | `test: check that a headerless spectrum retains its first row` |
| `build` | None | The way the software or container is built changed. | `build: use Python 3.12 in the Docker image` |

**If two types fit**, consider what the previous release did. Restoring a missing wavelength bin is a `fix` even if most of the work involved reorganising the reader. A separate commit demonstrating the problem in a test would use `test`.

**Breaking changes** take precedence over the table. If an input, script or saved file will cease to work, add `!` before the colon, as in `feat(inference)!: …`, or use a `BREAKING CHANGE:` footer. Explain how to adapt the analysis. While Speculate is on `0.x.y`, a breaking change increments the minor version.

### When the subject needs an explanation

Leave a blank line after the subject and describe the consequence. For example, a change to posterior reporting might read

```text
fix(inference): evaluate the spectrum at the selected posterior centre

For an asymmetric posterior the mean and median can differ.
Use the same parameter values in the spectrum plot and in the
exported Sirocco parameter file.
```

## Outputs

### What happens on a release?

In a version such as `0.6.0`, a **minor** change increments the middle number and resets the final number to zero. A **patch** increments the final number. You can see both in the release history, from `0.5.0` to `0.6.0` and from `0.1.0` to `0.1.1` respectively.

A push to `main` starts **Continuous Delivery**. The release tool examines the recognised commits since the previous release. It parses squash commits and ignores merge commits. If a patch and a minor change are both present, the minor change determines the release.

The [0.6.0 changelog](https://github.com/sirocco-rt/speculate/blob/v0.6.0/CHANGELOG.md) gives a real example. It lists a correction to the handling of posterior means and medians under **Bug Fixes**, and extended observation file support under **Features**. The preceding release was 0.5.0. Together the changes produced 0.6.0.

A documentation-only change can appear in a changelog without causing a release by itself.

| Where to look | What you will find |
| --- | --- |
| `pyproject.toml` and `_version.py` | The project version and the value available from Python |
| `CHANGELOG.md` | Changes grouped by release and type |
| `CITATION.cff` | The release version and date written before tagging |
| `v<version>` | The Git tag identifying the released source |

## Troubleshooting

- **The expected release is missing.** Check the final subject after squashing. Use lower-case types and a space after the colon. Although the version settings also list `Feat`, `Fix` and `Perf`, the pinned parser's allowed types are lower case. Use `fix:` for a correction.
- **I pushed to `dev` and expected a release candidate.** The release configuration defines `rc` for this branch. Automatic runs of **Continuous Delivery** are triggered by pushes to `main`. The workflow also allows a manual run.
- **The Space changed without a new version.** Synchronisation has its own triggers, including pushes to `main` and completion of **Continuous Delivery** on `main`.
- **The release job cannot write to GitHub.** Check the job log and the repository secret `SPECULATE_VERSIONING_BOT_TOKEN`. TODO(verify): Check the release account's current permissions and branch protection exceptions.

## References

[Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) · [Speculate release settings](https://github.com/sirocco-rt/speculate/blob/main/pyproject.toml) · [Continuous Delivery](https://github.com/sirocco-rt/speculate/blob/main/.github/workflows/release.yml) · [[Developer Notes — Editing Documentation]]
