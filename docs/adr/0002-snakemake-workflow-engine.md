# 0002. Snakemake runs every analysis step

- **Status:** Accepted
- **Date:** 16Dec2026

## Context

The analysis runs from a database snapshot through structure processing, labeling,
redundancy reduction, splitting, training and evaluation. Results are benchmarked
against published predictors, so the numbers have to be defensible and regenerable.

Development is local on WSL; the pipeline also has to run on a Linux cluster.

## Decision

Snakemake is the workflow engine. Every file in `results/` is reproducible by a
`snakemake` invocation driven by `config/config.yaml`. No analysis step is run by hand
and no result is produced outside the pipeline.

Workflow rules call the `tmbhmm` CLI and contain no logic of their own; the analysis
code in `src/tmbhmm/` stays importable and testable without Snakemake.

## Alternatives considered

- **Nextflow.** Would be an appropriate tool, but I'm already familiar with it and would
  like to familiarize myself with alternative well-used workflow management systems.
- **Scripts run by hand, or a Makefile.** Rejected: nothing would enforce that a figure
  in `results/` corresponds to the current code and config, which is the property the
  benchmark claims depend on.

## Consequences

- Snakemake is new to the project author; the pipeline carries a learning cost that an
  ad hoc approach would not.
- Every parameter that affects a result has to be reachable from `config/config.yaml`
  rather than edited in place.
- Cluster execution and conda deployment are configured in a profile rather than typed
  per run.
- Keeping logic out of rules means the HMM code can be tested by `pytest` without
  invoking the workflow at all.

## Revisit if

Not expected to be revisited. The reproducibility property is a stated claim of the
project.
