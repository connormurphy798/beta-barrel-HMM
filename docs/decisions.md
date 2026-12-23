# Decisions

Index of architecture and methodology decisions. Each row links to a record in
[`adr/`](adr/) giving the context, alternatives, and consequences.

This file and the records it points to are the authority on *why*. `log.md` records
what happened and when; `docs/pipeline.md` and `docs/dataset.md` describe what the
pipeline currently does. Where those need to explain a choice, they cite a number here.

Numbers are assigned in order and never reused. A decision that is replaced is not
edited or deleted: its status becomes `Superseded by NNNN` and the new record states
what changed. `Provisional` marks a decision being worked under but still open.

New records start from [`adr/TEMPLATE.md`](adr/TEMPLATE.md).

| No. | Date | Status | Decision |
| - | - | - | - |
| 0001 | 16Dec2026 | Accepted | [HMM is implemented from scratch in numpy](adr/0001-hmm-from-scratch.md) |
| 0002 | 16Dec2026 | Accepted | [Snakemake runs every analysis step](adr/0002-snakemake-workflow-engine.md) |
| 0003 | 16Dec2026 | Accepted | [Dependencies live in `environment.yml`; per-rule conda envs only for external binaries](adr/0003-environment-split.md) |
| 0004 | - | - | - |
| 0005 | - | - | - |
| 0006 | - | - | - |
| 0007 | - | - | - |
| 0008 | - | - | - |
| 0009 | - | - | - |
| 000 | - | - | - |
