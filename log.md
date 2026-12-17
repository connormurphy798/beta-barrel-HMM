## TODO

| Date added | Item | Notes |
| - | - | - |
| 16Dec2026 | Review diagram + prose describing pipeline steps 1–3 | Claude created a Mermaid diagram and summarized our conversations in paragraph form. I've started editing the prose for wording and conciseness, but further edits are necessary. The Mermaid diagram is also a draft that has yet to be reviewed. |
| 16Dec2026 | Verify Claude claims about dataset | Claude made several claims about the beta-barrel proteins available from OPM, specifically about lipid exposure and boundary sensitivity (calculations to verify, needs verification) and under "Dataset scope" (directly from OPM API, very likely correct but the numbers need a trail). Code needs to be incorporated either into the pipeline itself or in separate notebooks to verify these before they're stated as fact in the `README`. |
| 16Dec2026 | Signal peptide mismatch | DeepTMHMM and PRED-TMBB2 take full-length sequences with signal peptide; OPM excludes the signal peptide. Determine what to do about this. |
| 16Dec2026 | Benchmark contamination | Determine overlap between test set and training sets for published predictors. |

## 16Dec2026 (Wed)
- Designed initial steps of analysis pipeline:
    - Data collection from OPM
        - Fixed snapshot rather than Snakemake checkpoint
    - Filtering
        - Exclude secreted proteins, proteins with no transmembrane segments, and chains not constituting a full barrel (note that these happen at different pipeline stages)
        - Include odd-stranded barrels (from mitochondria) and barrels with protein contacts (e.g. trimeric porins)
    - Labeling, including:
        - Assignment to "transmembrane" according to belonging to a DSSP-annotated beta strand that crosses the membrane. Decision was made largely based on that a purely coordinate-based assignment would be highly sensitive to the somewhat arbitrary assignment of the membrane boundary.
        - Inference for unresolved residues (training only).
    - Annotation with lipid exposure
    - MMseqs2 clustering. Cross-validation fold design based on both clusters and OPM family annotations to avoid homology leakage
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