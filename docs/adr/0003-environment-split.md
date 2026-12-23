# 0003. Dependencies live in `environment.yml`; per-rule conda envs only for external binaries

- **Status:** Accepted
- **Date:** 16Dec2026

## Context

The canonical Snakemake idiom is one conda environment per tool, declared per rule, so
that the workflow itself pins every version it depends on.

This pipeline does not fit that shape cleanly. It is mostly a wrapper around a single
custom Python package, `tmbhmm`, with two external binaries: DSSP in the labeling step
and MMseqs2 in the redundancy reduction step. Applying the idiom to `tmbhmm` would mean
a rule environment containing the project's own unreleased package, which can only be
satisfied by an editable install inside that environment.

## Decision

- `environment.yml` is both the development environment and the Python runtime
  environment: Snakemake, numpy, the test and lint tools, and the notebook
  dependencies. Versions are pinned to major.minor (`numpy=x.y`, not `numpy` or
  `numpy=x.y.z`).
- `pyproject.toml` declares the package name, the `src/` layout and the `tmbhmm`
  console entry point, and nothing else. Runtime dependencies are not duplicated there.
- Rules that call an external binary declare their own environment in `workflow/envs/`,
  referenced as `conda: "../envs/<tool>.yaml"`. The current cases are DSSP
  (`envs/dssp.yaml`, used by `assign_ss`) and MMseqs2 (`envs/mmseqs.yaml`, used by
  `mmseqs_cluster`).
- Rules that call the `tmbhmm` CLI declare no environment and run in the environment
  Snakemake was launched from. `workflow/envs/tmbhmm.yaml` was deleted.
- Install is `conda env create -f environment.yml` followed by `pip install -e .`.

## Alternatives considered

- **A rule environment for `tmbhmm` itself.** Rejected: it would require an editable
  install inside the rule environment, which is a workaround for an unreleased package
  rather than the idiom it imitates. It would also mean the package was installed twice
  with no guarantee the two agreed.
- **Runtime dependencies in `pyproject.toml`, with conda used only for binaries.**
  Rejected: it splits the dependency list across two files that then have to be kept in
  step, and the pinning that matters for reproducibility is the conda one.

## Consequences

- Snakemake enforces the versions of DSSP and MMseqs2 but not the version of anything
  on the Python side. The Python environment is pinned by the committed `environment.yml` and
  the documented install procedure, not by the workflow.
  - That gap is a genuine limitation of the reproducibility claim in [0002](0002-snakemake-workflow-engine.md)
    and is to be stated as such in `docs/report.md`.
- Running the pipeline requires activating the project environment first; a bare
  `snakemake` from an unrelated environment will fail in the `tmbhmm` rules rather than
  silently using the wrong version.
- Conda deployment is switched on with `--sdm conda` (older spelling `--use-conda`) in a
  profile rather than typed per run, with `--conda-prefix` pointing at a shared cache on
  the cluster.

## Revisit if

`tmbhmm` is released. A rule environment pinning a released version would close the gap
above and bring the Python side under the same enforcement as the external binaries,
at which point
the per-rule idiom becomes the right choice rather than a workaround.
