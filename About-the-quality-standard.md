### As the European branch of the EBP project, ERGA is aligned with its genome assembly standards.

Briefly, the following metrics and criteria are to be considered in particular:

**Contiguity**
- _Contig N50_
- _Scaffold N50_
- _Gaps/Gbp_

**Correctness**
- _Quality Value (QV)_
- _K-mer false duplications_

**Completeness**
- _K-mer completeness_
- _Single-copy conserved genes (BUSCO)_

**Other criteria**
- _% Sequence assigned to candidate chromosomal sequences_
- _Sex chromosome identification_

<br />

Contiguity and correctness metrics are summarised with the EBP quality notation **A.B.Qn**:
- **A**: log10 of the contig N50, rounded down
- **B**: log10 of the scaffold N50, rounded down
- **n**: the QV

> log10(10,000)=4, log10(100,000)=5, log10(1,000,000)=6, log10(10,000,000)=7 ...

If an N50 is at chromosome scale, its log10 value is replaced by a **C**. For example, **6.C.Q40** means a contig N50 of at least 1 Mb, chromosome-scale scaffolds and fewer than 1 error in 10,000 bases.

<br />

### Standards for different scenarios
The target mainly depends on how much DNA can be obtained from one individual:

| Scenario | DNA per individual | Standard |
|---|---|---|
| Standard material | > 0.5 µg | **6.C.Q40** |
| Limited material (ultra-low input) | < 0.1 µg | **5.C.Q40** (contig N50 relaxed to > 100 kb) |
| Extremely limited material | < 1 ng | **5.6.Q40** (5.C.Q40 encouraged where possible) |

The EAR always checks against the standard-material target (6.C.Q40). For low-input or pooled samples, please say so in the curation notes (shown as "Comments" in the report), so reviewers read the metrics against the right target.

<br />

### Further notes
Not all metrics can always be met, and the thresholds should be read in the biological context of the species. For example:
- K-mer completeness can be lowered by contamination, symbionts or other non-host DNA (e.g. in sponges and algae).
- BUSCO scores can be unrepresentative when the species is distant from those used to build the lineage dataset, and duplication is naturally high in incompletely rediploidised polyploids and in large genomes rich in repeats with paralogs.

Failing to meet a standard does not prevent submission or publication, as lower-quality assemblies still have value; the aim is to revisit them as improvements become practical.
