# Dataset scope

**Please note that the text in this section has been drafted by Claude and is not yet
reviewed.**

OPM's β-barrel transmembrane class contains (as of 16Dec2026) 459 primary structures. The
model targets the outer-membrane barrel architecture described above, so the dataset is
restricted by membrane type:

| Membrane | Entries | |
|---|---|---|
| Gram-negative outer | 375 | included |
| Mitochondrial outer | 30 | included |
| Chloroplast outer | 2 | included |
| Secreted | 48 | excluded |
| Other | 4 | excluded |

The 48 secreted entries are β-barrel pore-forming toxins: aerolysin, anthrax
protective antigen, the hemolysin, leukocidin and gasdermin families. These assemble a
barrel cooperatively, each chain contributing only one or two β-hairpins to a pore in a
host membrane: a γ-hemolysin protomer crosses the bilayer twice in 284 residues, with
the remainder forming an extracellular cap. A single chain has none of the alternating
topology this model represents, so including them would corrupt the transition
parameters.

The same reasoning excludes a set of outer-membrane proteins that build one barrel
cooperatively from several chains. TolC-like efflux proteins, secretins, CsgG curli
transporters, the flagellar L-ring and trimeric autotransporters all assemble a barrel
from protomers contributing roughly four strands each: a TolC chain is 428 residues
that cross the membrane four times, most of its length forming a periplasmic helical
tunnel. Per chain these are the same situation as the toxins. Around 42 entries across
those five families are affected, leaving on the order of 360 entries, though the
authoritative count comes from the per-chain traversal test rather than from family
names — trimeric autotransporters are easy to miss on a family blacklist.

Oligomers whose chains are each a complete barrel are retained. A porin trimer is three
independent 16-stranded barrels that associate; OPM reports 48 segments for it because
it counts the assembly, not because any barrel is shared. OPM's segment count divided
by chain count cannot distinguish the two cases: the TOM complex reports about 4.6
segments per chain only because a complete 19-stranded Tom40 is counted alongside
several small accessory subunits. This is why the decision is made from per-chain
traversals computed from coordinates.

Of the 407 entries that remain, 6 are annotated with no transmembrane segments —
soluble fragments and accessory complexes such as isolated BamA domains — leaving
**401 candidate entries**. These are OPM "primary structures", already one entry per
protein; a further 253 secondary representations of the same proteins are not
retrieved.
