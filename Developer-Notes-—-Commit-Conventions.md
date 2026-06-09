# Commit Conventions

Speculate uses [Conventional Commits](https://www.conventionalcommits.org/) with [python-semantic-release](https://python-semantic-release.readthedocs.io/) to automate versioning. The version number is determined entirely from your commit messages — **no manual version bumps needed**.

> ← Back to [[Developer Notes]]

---

## Format

```
<type>(<optional scope>): <description>

<optional body>

<optional footer>
```

## Commit Types

| Type | Version Bump | When to Use | Example |
|------|-------------|-------------|---------|
| `feat:` | **Minor** (0.X.0) | A new feature or capability | `feat: add benchmark comparison mode` |
| `fix:` | **Patch** (0.0.X) | A bug fix | `fix: correct wavelength grid interpolation` |
| `perf:` | **Patch** (0.0.X) | A performance improvement | `perf: speed up PCA diagonalisation` |
| `docs:` | No release | Documentation only changes | `docs: update README installation steps` |
| `chore:` | No release | Maintenance / dependency updates | `chore: update requirements.txt` |
| `ci:` | No release | CI/CD workflow changes | `ci: add deployment timeout` |
| `refactor:` | No release | Code restructuring (no behaviour change) | `refactor: extract grid loading into helper` |
| `style:` | No release | Formatting, whitespace, etc. | `style: fix indentation in speculate.py` |
| `test:` | No release | Adding or updating tests | `test: add regression test for emulator` |
| `build:` | No release | Build system changes | `build: update Dockerfile base image` |

## Breaking Changes

For changes that break backwards compatibility, add `!` after the type or include `BREAKING CHANGE:` in the commit footer:

```
feat!: change emulator file format to v2

BREAKING CHANGE: Emulator files from v0.x are no longer compatible.
Load them with the migration tool first.
```

> **Note:** While Speculate is at version `0.x.y`, breaking changes only trigger a **minor** bump (not major). This is controlled by the `major_on_zero = false` setting so we can iterate quickly during early development.

## Using Scopes

Scopes are optional but help categorise changes:

```
feat(training): add early stopping to emulator training
fix(inference): handle missing observation file gracefully  
perf(grid): cache PCA weight calculations
docs(wiki): add developer notes page
```

Common scopes for Speculate: `training`, `inference`, `grid`, `inspector`, `benchmark`, `ui`, `docker`.

## Multi-line Commits

For more context, use a commit body:

```
fix(inference): correct MCMC chain convergence check

The previous Gelman-Rubin threshold was too strict for
low-dimensional parameter spaces, causing false convergence
warnings. Relaxed from 1.01 to 1.05.
```

## What Triggers a Release?

When commits are merged into `main`:
1. **python-semantic-release** scans all new commits since the last tag
2. If any `feat:` commits exist → **minor** bump
3. If only `fix:`/`perf:` commits exist → **patch** bump
4. If only `docs:`/`chore:`/`ci:` etc. → **no release**
5. The highest priority bump wins (feat > fix > no release)

## Dev Branch Pre-releases

Commits pushed to `dev` produce **release candidate** versions (e.g., `0.2.0-rc.1`). These are pre-release tags and don't affect the stable version on `main`.

---

## Versioning Workflow

```
dev branch                          main branch
    │                                    │
    ├─ feat: add new feature             │
    ├─ fix: bug fix          ──PR──►     ├─ merge commit
    │                                    │   → semantic-release runs
    │                                    │   → CITATION.cff metadata synced
    │                                    │   → v0.2.0 tag created
    │                                    │   → GitHub Release published
    │                                    │   → HuggingFace Space synced
```

### Where the Version Lives

| File | Purpose |
|------|---------|
| `pyproject.toml` (`project.version`) | Canonical version — updated by semantic-release |
| `_version.py` (`__version__`) | Importable version for use in Python code |
| `CHANGELOG.md` | Auto-generated changelog from commit messages |
| `CITATION.cff` | Citation version and release date — updated before the release tag is created |
| GitHub Releases | Auto-created with release notes |

`CITATION.cff` is included in the semantic-release commit via the configured release build command, so the Git tag points at the same source tree that users download. The file does not store the release commit SHA because a commit cannot contain its own final hash; the Git tag is the stable pointer to the exact release commit.

### Branch Strategy

| Branch | Purpose | Release Type |
|--------|---------|--------------|
| `main` | Stable releases, deployed to HuggingFace | Full releases (`0.2.0`) |
| `dev` | Active development, testing | Pre-releases (`0.2.0-rc.1`) |
| `feat/*`, `fix/*` | Feature/fix branches off `dev` | No releases |

---

## Python-Semantic-Versioning Authentication

The release workflow uses a **fine-grained Personal Access Token (PAT)** stored as the repository secret `SPECULATE_VERSIONING_BOT_TOKEN`. This token allows python-semantic-release to push version bump commits and tags directly to `main`, bypassing the branch protection ruleset.

- The PAT is scoped to the `speculate` repository only, with **Contents: Read and Write** permission.
- The token owner's account must have **Write** access to the repository (which satisfies the ruleset bypass).
- Without the PAT, the workflow would use the default `GITHUB_TOKEN`, which is blocked by branch protection.

> **Token Expiry:** Fine-grained PATs expire according to their GitHub token settings. When this token expires, the release workflow cannot push version bump commits or tags. To renew it, generate a new fine-grained token at GitHub → Settings → Developer Settings → Fine-grained tokens, then update the `SPECULATE_VERSIONING_BOT_TOKEN` secret in the repository settings.

---

## Quick Reference

```bash
# Good commits ✓
git commit -m "feat: add GP diagnostic plots to training notebook"
git commit -m "fix: handle NaN values in spectral data"
git commit -m "docs: update installation guide for conda"
git commit -m "chore: pin numpy version in requirements.txt"

# Bad commits ✗ (won't trigger correct versioning)
git commit -m "updated stuff"
git commit -m "WIP"
git commit -m "fixed bug"
```
