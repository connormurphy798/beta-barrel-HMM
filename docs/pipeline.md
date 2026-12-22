# Pipeline

The whole analysis is a Snakemake workflow driven by `config/config.yaml`; every file
under `data/raw/` and `results/` is reproducible from a `snakemake` invocation. The
diagram below describes the **planned** design—the workflow files are still empty
placeholders, and the training and evaluation stages are not yet designed.

```mermaid
flowchart TD
    CFG[/"config/config.yaml<br/>membranes, thresholds, seed"/]
    SNAP[/"config/opm_snapshot.tsv<br/>committed accession list"/]

    subgraph S1["1. Acquire"]
        R1["rule filter_snapshot"]
        F1(["data/raw/opm/index.tsv"])
        R2["rule fetch_structure<br/>one job per PDB ID"]
        F2(["data/raw/opm/pdb/{pdbid}.pdb"])
        R1 --> F1 --> R2 --> F2
    end

    subgraph S2["2. Label"]
        R0["rule sanitize_structure<br/>strip DUM, solvent, auxiliary chains<br/>keep REMARK half-thickness"]
        F0(["data/processed/clean/{pdbid}.pdb<br/>assembly scope"])
        R3["rule extract_chains<br/>split chains, drop duplicates"]
        F3(["data/processed/chains/{pdbid}_{chain}.pdb<br/>chain scope"])
        R4["rule assign_ss<br/>one job per scope<br/>envs/dssp.yaml"]
        F4C(["{pdbid}_{chain}.dssp<br/>strand, accessibility in isolation"])
        F4A(["{pdbid}.dssp<br/>accessibility in assembly"])
        R5["rule label_residues<br/>strand and membrane crossing"]
        R6["rule infer_gaps<br/>guarded, marks provenance"]
        R7["rule validate_topology<br/>per-chain traversals, plug detection"]
        R10["rule lipid_exposure<br/>depth, accessibility, direction"]
        R11["rule build_dataset"]
        F6(["data/processed/dataset.tsv<br/>label, provenance, exposure, z-only label"])
        R0 --> F0 --> R3 --> F3
        F3 --> R4 --> F4C
        F0 --> R4 --> F4A
        F3 --> R5
        F4C --> R5
        F3 --> R10
        F4C --> R10
        F4A --> R10
        R5 --> R6 --> R7 --> R11 --> F6
        R10 --> R11
    end

    subgraph S3["3. Reduce redundancy and split"]
        R8["rule mmseqs_cluster<br/>envs/mmseqs.yaml"]
        R9["rule assign_folds<br/>whole clusters to folds"]
        F9(["data/processed/splits.json"])
        R8 --> R9 --> F9
    end

    SNAP --> R1
    CFG --> R1
    F2 --> R0
    F6 --> R8
    F6 --> R9
    F9 -.-> NEXT(["train, evaluate (TODO)"])
    CFG -.-> R0
    CFG -.-> R5
    CFG -.-> R8
    CFG -.-> R9
```

## 1. Acquire

OPM provides its catalog from a JSON backend and its membrane-positioned coordinate
files as static PDBs. Rather than query OPM on every run, the accession list is resolved
once and committed to `config/` as a dataset snapshot. This keeps the Snakemake DAG
static and pins the dataset so that results do not change with changes to OPM.

`filter_snapshot` applies the scope rules [in Dataset scope](dataset.md) and `fetch_structure`
then downloads one coordinate file per retained entry.

## 2. Label

Each OPM coordinate file is positioned so that the membrane normal lies along *z* and
the bilayer midplane is at *z* = 0, with dummy `DUM` atoms marking the bilayer
boundaries and a `REMARK` line giving half the bilayer thickness. A residue's *z*
relative to that half-thickness therefore gives its compartment.

Two complications are handled explicitly:

- **Which side is which.** The sign of *z* is not fixed across the database, so the
  periplasmic side is resolved per entry from OPM's topology-orientation field.
- **What counts as transmembrane.** A residue is considered transmembrane if it belongs
  to a β-strand (DSSP) that crosses the bilayer (according to *z*)[^tm-logic].

`infer_gaps` addresses structurally unresolved residues, which in these structures fall
disproportionately in extracellular loops. Because transmembrane segments in a β-barrel
are strands, and strands are ordered, a disordered stretch cannot be a membrane
crossing. A gap flanked on both sides by residues in the same compartment is therefore
a loop in that compartment, and its label is determined by topology. Inference is
applied only for unresolved regions with matching flanking compartments and a strand count
consistent with the expected barrel. No inference is performed for unanchored terminal tails.
Every residue carries a provenance flag recording whether its label was observed or
inferred. Inferred labels are training data only and are excluded from evaluation.

`validate_topology` is where incomplete barrels are rejected. It counts how many times
each individual chain traverses the bilayer, determined from the coordinates as opposed to
OPM's annotation, and keeps only chains that form a complete barrel on their own. The minimum
barrel size is to be set in `config/config.yaml` at 8 in accordance with the size of the smallest
known transmembrane β-barrels. `validate_topology` does not check parity; odd-stranded barrels
(e.g. all mitochondrial mitochondrial β-barrels in the dataset) are allowed.

`lipid_exposure` annotates the structural environment of each residue. OPM coordinate files
don't contain the bilayer, only the `DUM` atoms marking its boundaries, so lipid contact cannot
be measured directly. `lipid_exposure` instead records four quantities computed per residue
from which a lipid exposure state will later be determined:

- **Depth**: the *z* of the side-chain centroid relative to the half-thickness.
- **Accessibility**: two values indicating solvent accessibility of the residue for (1) the chain in
  isolation (giving burial within a chain's own fold) and (2) the chain in the full assembly. The
  difference between these gives burial by a neighboring protomer.
- **Direction**: whether the side chain points outward from the barrel wall or into the lumen.

Both accessibilities come from DSSP, run once per chain and once per assembly. Depth and the
two accessibilities are recorded for every residue, since all three are defined everywhere and
cost nothing beyond files the pipeline already produces. Direction, and the categories below,
apply only to residues in a membrane-crossing strand: a barrel wall has no outward face at a
periplasmic turn, and forcing a category there would invent structure that is not present.

Environments are derived from these downstream. An outward-facing residue buried in
isolation is wall-occluded: occluded by its own chain rather than by lipid or a partner,
typically a loop lying over the rim or a crevice between strands. One accessible in
isolation but buried in the assembly is chain-interface, whatever its depth: the oligomeric
contact is the environment of interest, and it does not stop being one at the headgroups.
One accessible in the assembly is lipid-facing within the membrane boundary and
beyond-boundary past it, the latter being the region in which the aromatic girdle of Trp and
Tyr is expected. An inward-facing residue lines the lumen when it is accessible in
isolation, and is lumen-occluded when it is not; depth is not consulted on the inward side,
since the lumen is aqueous on both sides of the boundary. Because the stored quantities are
continuous, a category can be recomputed at a shifted boundary, so any compositional
difference can be reported together with its sensitivity to that shift.

As a decision procedure, with cutoff names standing in for values yet to be set in
`config/config.yaml`:

```mermaid
flowchart TD
    START(["residue in a membrane-crossing strand"])
    D1{"direction"}
    D2{"ACC_iso ≥ acc_min ?"}
    D3{"ACC_asm ≥ acc_min ?"}
    D4{"depth within ± half_thickness ?"}
    D5{"ACC_iso ≥ acc_min ?"}
    C1(["wall-occluded"])
    C2(["chain-interface"])
    C3(["lipid-facing"])
    C4(["beyond-boundary"])
    C5(["lumen"])
    C6(["lumen-occluded"])

    START --> D1
    D1 -- outward --> D2
    D1 -- inward --> D5
    D2 -- no --> C1
    D2 -- yes --> D3
    D3 -- no --> C2
    D3 -- yes --> D4
    D4 -- yes --> C3
    D4 -- no --> C4
    D5 -- yes --> C5
    D5 -- no --> C6
```

`ACC_iso` and `ACC_asm` are the two accessibilities, normalised to relative accessibility so
that one cutoff applies to every residue type. `acc_min` is therefore the only accessibility
cutoff the procedure needs: applied to the isolated chain it separates occluded from exposed,
and applied to the assembly it separates partner-buried from lipid-facing. `half_thickness`
comes from the OPM `REMARK` per entry; the sensitivity check sweeps an offset around it.

The two axes serve different purposes. Direction is a candidate for the state architecture:
alternation along a strand is positional, so it can be carried by the transition structure
and exploited without the model knowing any residue's environment (cf. the dyad repeat used
by BOCTOPUS2). Accessibility cannot be—which face of a barrel meets a neighboring protomer
is arbitrary with respect to sequence position, and no accessibility is available at
prediction time, where only sequence is known. Its role is diagnostic: to test whether a
single outward-facing emission distribution is a mixture of two separable populations, and
if so whether the compositional difference is large enough, and interface residues numerous
enough across the dataset, to justify splitting the state. The bar for that split is to be
fixed before the comparison is run. Proteins are not filtered on exposure.

## 3. Reduce redundancy and split

`mmseqs_cluster` clusters the dataset by sequence identity and coverage at thresholds
set in `config/config.yaml`. Similarly to procedures used in training PRED-TMBB2
and BOCTOPUS2, cross-validation folds are assigned according to both sequence clusters
and OPM family annotations to avoid leakage due to homology not captured at the sequence
level.

`assign_folds` assigns clusters (rather than individual sequences) to folds; splitting at
the sequence level would again cause leakage.

[^tm-logic]: Considering strand alone would incorrectly mark plug domains (as in TonB) and non-transmembrane
β-sheets (as in BamA's POTRA domains) transmembrane. Position alone makes residue assignment highly sensitive to the
precise membrane boundary, which is an arbitrary cutoff: shifting the boundary by 1 Å reassigns 9–13% of residues in
OmpA, OmpC and VDAC, comparable to the accuracy differences between the predictors benchmarked here. Whether
a strand crosses the membrane is a stable question while whether a residue lies inside the boundary is not, since
a barrel strand crosses by a wide margin. The position-only assignment is kept as a separate column.
