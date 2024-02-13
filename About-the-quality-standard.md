### As the European branch of the EBP project, ERGA is aligned with its genome assembly standards.

Please have a look at the [EBP Report on Assembly Standards](https://www.earthbiogenome.org/report-on-assembly-standards) for further details. Briefly, the following metrics and criteria are to be considered in particular:

**Contiguity**
- Contig N50
- Scaffold N50

**Correctness**
- QV

**Completeness**
- BUSCO
- Kmer Completeness

**Other criteria**
- % Sequence assigned to candidate chromosomal sequences
- Gaps/Gbps
- Sex chromosome identification

<br />

Contiguity and Correctness metrics can be summarised with the EBP quality format: log10(Cont N50).log10(Scaf N50).Q(QV value)
> log10(10,000)=4, log10(100,000)=5, log10(1,000,000)=6, log10(10,000,000)=7 ...

If the log10(N50) is "chromosomal scale", then the value is replaced by a **C**.

Minimum requirements are different depending on sample characteristics (sufficient tissue for DNA extraction) and genomic size (chromosomal N50 < 1 Mbp). The following table summarises the proposed metric values in each case:

<br />
<br />

![](https://github.com/ERGA-consortium/EARs/blob/main/misc/EBPv5.png)

<br />

**Important!** Sometimes, not all the metrics can be met (e.g., low BUSCO score due to a taxonomic group not being well represented).