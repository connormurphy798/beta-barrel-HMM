# CLAUDE.md

Guidance for Claude Code working in this repository.

## What this project is

An HMM-based predictor of transmembrane β-barrel (TMB) protein topology, trained on
experimental structures and benchmarked against existing predictors. See `README.md`
for the scientific background.

It is a solo portfolio project by a bioinformatics MS student. There is no faculty
advisor, no journal submission, and no conference deadline. **The point is not to produce
the artifact as fast as possible — it is for the user to be able to explain and defend
every part of it.** Work that reaches the repo without the user understanding it defeats
the purpose, even when it is correct.

## Division of labor

The user writes the science. Claude writes the plumbing.

**Claude may write, on request:**
- `pyproject.toml`, `environment.yml`, `workflow/envs/*.yaml`
- `.github/workflows/ci.yml` and other CI configuration
- `.gitignore`, packaging and install scaffolding
- Argument parsing and I/O boilerplate in `src/tmbhmm/cli.py` and `src/tmbhmm/io.py`,
  where it is mechanical rather than methodological

**The user writes, alone:**
- The HMM itself: `hmm.py`, `model.py`, `train.py`, `evaluate.py`
- Everything in `tests/`
- Snakemake rules in `workflow/`
- `log.md` and `docs/report.md`
- `me.md` — never edit this file; propose changes and the user applies them

For the user's files, Claude explains, sketches on the whiteboard (pseudocode or an API
shape in chat), reviews, and debugs. Claude does not write them into the repo. If asked
to explain what a test should check, name the invariants — do not supply the test code
unless the user explicitly asks for it.

## Teaching

Snakemake and Python packaging/tooling (`pyproject.toml`, `pytest`, `ruff`) are new to
the user. For anything in that category, **explain the concept and why it works before
touching files.** The user has asked to learn these, not to receive them.

The user is already fluent in Python (pandas/numpy/matplotlib), data structures and
algorithms, the Linux CLI, Conda, Nextflow, and molecular/evolutionary biology. Do not
explain those.

## Disagreement

If a design or scientific decision looks wrong — a leaky train/test split, an
inappropriate metric, a state architecture that cannot represent the biology — **stop and
raise it before implementing.** Do not build something methodologically unsound and
flag it afterward. Once the user has heard the objection and reaffirmed the decision,
implement it their way without further argument.

## Fixed technical decisions

Do not propose alternatives to these.

- **The HMM is implemented from scratch in numpy.** No `hmmlearn`, `pomegranate`, or
  equivalent. Writing forward/backward, Viterbi, and posterior decoding by hand is the
  substance of the project.
- **Snakemake runs everything.** Every file in `results/` is reproducible by a
  `snakemake` invocation driven by `config/config.yaml`. No analysis step is run by hand,
  and no result is produced outside the pipeline.
- **`environment.yml` is the development and Python environment**, pinned to
  major.minor (`numpy=2.1`, not `numpy` or `numpy=2.1.3`): Snakemake, numpy, the test
  and lint tools, and whatever the notebooks need. `pyproject.toml` declares the package
  name, the `src/` layout, and the `tmbhmm` console entry point — nothing else. Install
  is `conda env create -f environment.yml` then `pip install -e .`.
- **Rules that call external binaries declare their own conda env** in
  `workflow/envs/`, referenced as `conda: "../envs/<tool>.yaml"` — paths resolve
  relative to the `.smk` file declaring the rule, not the working directory. MMseqs2 is
  the only current case. Rules that call the `tmbhmm` CLI declare no env and run in the
  environment Snakemake was launched from. Do not add a per-rule env for `tmbhmm`
  itself: an editable install inside a rule env is a workaround for an unreleased
  package, not the idiom. Conda deployment is switched on with `--sdm conda` (older
  spelling `--use-conda`) set in a profile rather than typed each run, with
  `--conda-prefix` pointing at a shared cache on the cluster.
- A consequence worth stating in `docs/report.md` as a limitation: the pipeline pins
  MMseqs2 itself, but the Python side is pinned by the committed `environment.yml` and
  the documented install rather than enforced by Snakemake. Releasing `tmbhmm` and
  pinning a released version in a rule env would close that gap.
- **`pytest` for tests, `ruff` for lint and format**, both enforced in CI.
- Analysis code lives in `src/tmbhmm/` and is importable and testable without Snakemake.
  Workflow rules call the CLI; they do not contain logic.

## Provisional decisions

The current plan, not yet locked. Work within these, but they are open to revision —
say so if something looks wrong.

- Training data from the OPM database.
- MMseqs2 for sequence-redundancy reduction before splitting.
- Benchmarked against published predictors (PRED-TMBB2, BOCTOPUS2, DeepTMHMM), with
  their predictions stored under `data/external_predictions/`.

Still undecided: the state architecture, the cross-validation scheme, and how external
predictions are obtained (web server vs. local install).

## Results integrity

This project's value depends on its numbers being real.

- Never invent, estimate, or placeholder a result, accuracy figure, or benchmark number.
- Never write a figure or table that was not produced by the pipeline.
- If a result looks wrong or too good, say so. Train/test leakage is the likely failure
  mode in a project of this shape; treat a surprisingly high score as a bug report.
- Report what the code actually does. If a step was skipped or a test fails, say that
  plainly.

## Git

Do not commit unless asked. Leave the working tree dirty and report what changed; the
commit history should be the user's own. When asked to commit, match the existing
message style (short imperative subject, no body) and do not add attribution lines
unless asked.

## Conventions

- Python ≥ 3.11, `src/` layout, package name `tmbhmm`.
- Run tests with `pytest`; lint with `ruff check .` and `ruff format .`.
- `data/raw/` and `results/` are pipeline-generated and gitignored. Nothing is written
  there by hand.
- Development happens on WSL locally; the pipeline should also run on a Singularity-
  capable Linux cluster. Avoid anything that assumes a local-only environment.
