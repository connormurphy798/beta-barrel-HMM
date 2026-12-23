# TODO

| No. | Date added | Item | Notes |
| - | - | - | - |
| 2 | 16Dec2026 | Verify Claude claims about dataset | Claude made several claims about the beta-barrel proteins available from OPM, specifically about lipid exposure and boundary sensitivity (calculations to verify, needs verification) and under "Dataset scope" (directly from OPM API, very likely correct but the numbers need a trail). Code needs to be incorporated either into the pipeline itself or in separate notebooks to verify these before they're stated as fact in the `README`. |
| 3 | 16Dec2026 | Signal peptide mismatch | DeepTMHMM and PRED-TMBB2 take full-length sequences with signal peptide; OPM excludes the signal peptide. Determine what to do about this. |
| 4 | 16Dec2026 | Benchmark contamination | Determine overlap between test set and training sets for published predictors. |
| 6 | 18Dec2026 | Avoiding homology leakage via clustering | For sequence clustering to eliminate leakage due to homology, what exactly will the approach to eliminating leakage based on the clustering be? Is each cluster assigned to a single cross-validation fold (as the pipeline currently describes), or is each cluster reduced to one representative sequence? For training [PRED-TMBB2](https://academic.oup.com/bioinformatics/article/32/17/i665/2450774#394414178) (see "Training and testing set") and [BOCTOPUS2](https://academic.oup.com/bioinformatics/article/32/10/1571/1743245#394386387), for example, they fully removed homologs from their training sets. However, it's possible that doing so is unnecessary as long as all homologs make it into the same fold. Also possible is that allowing the model to see several similar but non-identical sequences in training could help improve accuracy and reduce overfitting by giving more information about within what bounds sequence variation is tolerated (i.e. leads to the same topology), but I would need to think about that more. |
| 7 | 22Dec2026 | OPM PDB format | Figure out what OPM keeps from the deposited PDB files: are heteroatoms kept? | 
| 8 | 22Dec2026 | Identifying native protein chains | The filtered set of PDBs requires manual curation to determine which protein chains are parts of the native structure and which are purely experimental (e.g. Fabs used to help in crystallizing the beta-barrels). |
| 9 | 22Dec2026 | Exposure annotation cutoffs | Determining the environment of TM residues has been operationalized as a decision rule described in `README.md`. The precise cutoffs for those values (minimum accessibility, half-thickness offset, direction) need to be decided. |
| 10 | 22Dec2026 | Parity in TM strands as related to direction | TM beta strands have, in theory, one degree of freedom per strand rather than one per residue. Assessing direction could be done on a per-strand basis instead. Decide whether to try this. |
| 11 | 23Dec2026 | `pomegranate` compatibility + emission tying test | It's not clear whether `pomegranate` v0.14 would install against `numpy` 2.x; try to see if it would. Even if it does, it's unclear whether it supports a single emission distribution being shared across multiple states. We can test this by building a three-state model where two states share one distribution object, then checking `model.states[i].distribution is model.states[j].distribution` before and after `bake()`, with fitting being done with `algorithm='labeled'` on data with different symbol frequencies in the two states; if emission tying is supported, the above check should read `True` after `bake()` *and* two states' distributions should be identical. | 
| 12 | 23Dec2026 | Retroactive decisions | 9 decisions made before starting to log decisions formally have been identified. 3 of them have had `docs/adr/` documents written, with 6 yet to be done. |

# Week 2

## 23Dec2026 (Wed)
- Began tracking decisions formally in `docs/adr/`
    - Index `decisions.md`
    - Reviewed + edited 3 retroactive decision files (0001–0003) written by Claude
    - Identified 6 additional decisions (0004–0009) that still need documents written
- Reopened and reaffirmed [ADR 0001](docs/adr/0001-hmm-from-scratch.md) on building the HMM from scratch
    - Chose to use `hmmlearn` as a test oracle as described in ADR file

## 22Dec2026 (Tue)
- Reorganized documentation to separate design content of `README.md` into several files in `docs/`: `dataset.md`, `pipeline.md`, and `references.md`
- Resolved TODO 5 on ambiguity re: annotation of lipid exposure for TM residues:
    - Of the options given, went with a version of (2)
    - Storing solvent accessibility per residue both with and without other chains present
    - Calculate exposure annotation downstream based on accessibility with and without other chains, z, and direction in/out of lumen
    - See `README.md` for decision rules
    - Relatedly, clarified that:
        - exposure environment is exclusively diagnostic and not a model input since it is arbitrary with respect to sequence
        - all residues (incl. non-TM) get depth and accessibilities, but only TM residues get direction and an annotated category
- Decided on running DSSP per-chain rather than per-assembly; hydrogen bonding for single-chain beta-barrel is intra-chain, so the entire assembly shouldn't be necessary
- Changed pipeline:
    - new `sanitize_structure` rule for removing irrelevant (e.g. non protein) atoms
    - `assign_ss` moved downstream of `extract_chains` to reflect running DSSP per-chain

# Week 1

## 18Dec2026 (Fri)
- Revised prose in README "Pipeline" section
    - Reviewed Mermaid diagram
- Raised TODOs 5 (lipid exposure annotation ambiguity) and 6 (how to use clustering to eliminate homology leakage) 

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

# Completed TODOs

| No. | Date raised | Date resolved | Item | Description |
| - | - | - | - | - |
| 1 | 16Dec2026 | 18Dec2026 | Review diagram + prose describing pipeline steps 1–3 | Claude created a Mermaid diagram and summarized our conversations in paragraph form. I've started editing the prose for wording and conciseness, but further edits are necessary. The Mermaid diagram is also a draft that has yet to be reviewed. |
| 5 | 18Dec2026 | 22Dec2026 | Lipid exposure ambiguity | The pipeline step on annotation of lipid exposure for membrane residues specifies that a residue is to be annotated either lipid- or protein-exposed. However, there will almost certainly be residues labeled transmembrane on account of belonging to a transmembrane beta-strand that are nonetheless solvent-exposed (that is, they "peek" beyond the membrane). It remains to be decided how these residues will be annotated. The obvious options are (1) treat them as transmembrane regardless and annotate them as lipid- or protein-exposed accordingly, which is somewhat distasteful because they cannot be truly lipid-exposed if they're beyond the membrane, (2) label them solvent- or protein-exposed, which is more truthful but has the same problem of arbitrariness that motivated the [transmembrane labeling decision](#16dec2026-wed), or (3) fully exclude such residues from analyses of lipid exposure. |
