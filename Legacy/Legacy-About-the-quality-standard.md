> 📦 *This page is part of the **[Legacy](https://github.com/ERGA-consortium/EARs/wiki/Legacy)** wiki and is kept for reference.*

### As the European branch of the EBP project, ERGA is aligned with its genome assembly standards.

Briefly, the following metrics and criteria are to be considered in particular:

**Contiguity**
- _Contig N50_
- _Scaffold N50_

**Correctness**
- _Quality Value (QV)_

**Completeness**
- _Single-copy genes presence (BUSCO)_
- _Kmer Completeness_

**Other criteria**
- _% Sequence assigned to candidate chromosomal sequences_
- _Gaps/Gbps_
- _Sex chromosome identification_

<br />

Contiguity and Correctness metrics can be summarised with the EBP quality format: `log10(Cont_N50).log10(Scaf_N50).Q(QV_value)` 
> log10(10,000)=4, log10(100,000)=5, log10(1,000,000)=6, log10(10,000,000)=7 ...

If N50 is "chromosomal scale", then the log10 value is replaced by a **C**.

<br />

### Standards for different scenarios
Minimum requirements are different depending on sample characteristics (sufficient tissue for DNA extraction) and genomic size (chromosomal N50 < 1 Mbp). Please have a look at the [EBP Report on Assembly Standards](https://www.earthbiogenome.org/report-on-assembly-standards) for further details. The following table summarises the proposed metric values in each case:

<br />
<br />

![](https://github.com/ERGA-consortium/EARs/blob/main/misc/EBPv5.png)

<br />

### Further notes
Sometimes, not all the metrics can be met (e.g., low BUSCO score due to a taxonomic group not being well represented).