## 16Dec2026 (Wed)
- Decided on environment management paradigm in conversation with Claude. Canonical Snakemake strategy of "one tool, one conda env" is followed for external binaries but not the project's own package since the pipeline is mostly a wrapper around a custom Python package rather than a stitching together of existing tools.
    - `environment.yml` contains dependencies for both the development environment and the Python environment for the package. These dependencies do *not* live in `pyproject.toml`, which has only package metadata and CLI entry point.
    - Snakemake rules using external binaries use their own conda envs in `workflow/envs/`. Deleted `workflow/envs/tmbhmm.yaml`.
    - Rules calling the `tmbhmm` CLI inherit the launching environment rather than declaring their own env. A rule env containing the package would require an editable install. If `tmbhmm` is published, a rule env with the released version would be preferable.
    - This carries the limitation that Snakemake enforces the version for any binaries used in rules but not Python, which is pinned by `environment.yml`.
- Wrote CLAUDE.md
    - `pytest` and `ruff` as test/lint stack
    - HMM implemented from scratch (no `hmmlearn`)
    - division of labor between CLM and Claude

## 15Dec2026 (Tue)
- Added repository scaffolding, no files written yet
- Set up Linux workspace on local machine.
- Created beta-barrel-HMM repository.
- Wrote README background on TMBs and topology prediction.

## 14Dec2026 (Mon)
- Literature review on PRED-TMBB, BOCTOPUS, beta-barrel structural biology. 