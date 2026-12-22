# Developer Notes

Check the local app, run the supplied tests and find the guidance for releases, documentation and new grids.

---

## Overview

Check the effect of your change on the analysis. If you change the observation reader, for example, verify that a headerless file keeps its first wavelength bin and that the errors reach the fit in the correct units.

## Availability

| Mode | Access |
| --- | --- |
| Local install | Test the suite in its Python environment or build the Docker image. |
| HuggingFace Space | Check the hosted sidebar, [[Grid Inspector]] and pre-trained [[Quick Fit]] workflow. |

## Workflow

### Where does my change go?

- **Code changes** belong in [Speculate](https://github.com/sirocco-rt/speculate/pulls). Use [[Developer Notes — Commit Conventions]]. Pull requests targeting `main` trigger the file-size check. A push to `main` triggers the release workflow.
- **Wiki changes** belong in `speculate.wiki` on `master`. A wiki commit has no effect on the application version. See [[Developer Notes — Editing Documentation]].

TODO(verify): Confirm whether contributors should branch from `main` or `dev` and which branch maintainers prefer for new pull requests.

### Check the behaviour you changed

Follow [[Installation]] and activate the environment. In the [Speculate repository](https://github.com/sirocco-rt/speculate), choose a test according to the change you made.

| Change | Useful check | What it exercises |
| --- | --- | --- |
| Observation files | `python -m unittest discover -s tests -p test_observation_files.py` | Named and headerless tables, file management, examples and notebook controls |
| Inference or posterior reporting | `python -m unittest discover -s tests -p test_posterior_summary.py` | Distance transformations, frozen parameters, summary selection, spectra and exports |
| New grid | [[Developer Notes — Adding New Grids]] | Run ordering, viewing angles and physical conversions |

To run both test files use

```bash
python -m unittest discover -s tests
```

### Check the Docker image

After changing the dependencies or launch command, test the container from the directory containing the Dockerfile.

```bash
docker build -t marimo-app .
docker run -it --rm -p 7860:7860 marimo-app
```

Open `http://localhost:7860`. Check the Home banner before testing the relevant notebook. Review [[Developer Notes — Editing Documentation]] when user-visible behaviour changes.

## Controls

The Docker command maps port 7860 to the container. The local **HuggingFace Space Mode** switch previews the hosted Home sidebar. Use the corresponding switches inside Grid Inspector and Quick Fit to test their hosted behaviour.

## Outputs

Look for the number of tests run and the final status in your terminal. For a change to an upload control, for instance, inspect a named spectrum and a headerless one. Both should retain their first data row. To check how accurately an emulator reproduces spectra, run the appropriate tier of [[Benchmark Suite]]. A passing file-reader test cannot establish that accuracy.

## Troubleshooting

If the test runner finds no tests, check that you are in the code repository root and that `tests/test_observation_files.py` and `tests/test_posterior_summary.py` are present.

## References

- [[Developer Notes — Commit Conventions]]
- [[Developer Notes — Editing Documentation]]
- [[Developer Notes — Adding New Grids]]
- [Local Docker instructions](https://github.com/sirocco-rt/speculate/blob/main/development.md)
