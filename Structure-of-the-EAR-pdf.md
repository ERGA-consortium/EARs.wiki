**All the sections of the PDF report are described below, in the order they appear.**

<br />

### Page 1

**Header.** The report title, the version of `make_EAR.py` that generated it, and the tags given by the user (e.g. `ERGA-BGE`, `ERGA-Community`).

**Species table.** TxID, ToLID, Species, Class and Order. Species and ToLID are provided by the user. The ToLID is checked against the ToLID registry: a ToLID the registry doesn't know stops the report, while an unreachable registry only gives a warning in the log. TxID, Class and Order are retrieved from GoaT using the species name. When GoaT only knows the genus, genus-level values are used and marked as such.

**Genome traits table.** Expected and observed values:
- _Haploid size_: expected from GoaT; observed is the total length of the largest haplotype.
- _Haploid number_: expected from GoaT, with its source (e.g. direct or ancestor); observed is provided by the user.
- _Ploidy_: expected from GoaT, with its source; observed is provided by the user.
- _Sample sex_: expected is the sex recorded for the sample, and observed is the one found after curation; both are provided by the user.

**EBP metrics summary.** The obtained EBP quality metric for each haplotype. When the N50 looks chromosome-scale, an estimated version with **C** is added, e.g. `6.8.Q64 (estimated 6.C.Q64)`. See [About the quality standard] for the notation.

**Flags.** Automatic warnings for metrics likely below the EBP recommended standards, for observed genome traits that differ from the expected ones (haploid size by more than 20%, haploid number, ploidy, sample sex) and for additional checks. See [About the quality standard] for the full list of checks.

**Curator notes.**
- _Comments_: free text from the user, e.g. curation decisions or sample input (low input, pooled).
- _Hi-C contact map temp link_: one [LINK] per haplotype to the Pretext contact map (a file or a folder), provided by the user. These links are temporary and may not remain valid.

***

<br />

### Page 2

**Quality metrics table.** One column per haplotype:
- _Total bp, GC %, Gaps/Gbp, Total gap bp, Scaffolds, Scaffold N50/L50/L90, Contigs, Contig N50/L50/L90_: from gfastats.
- _QV, Kmer compl.,Kmer dupl._: from Merqury or MerquryFK.
- _BUSCO sing., dupl., frag., miss._: from BUSCO or compleasm.

Below the table:
- _K-mer tool_: the tool used, Merqury or MerquryFK. For two haplotypes, the combined QV and k-mer completeness are shown too.
- _BUSCO line_: the BUSCO or compleasm version and the lineage dataset. If they differ between haplotypes, a warning is shown instead.

***

<br />

### Page 3

**K-mer spectra.** Merqury or MerquryFK plots: the spectra-asm plot, the copy-number spectra plot of each haplotype, and the combined copy-number spectra plot.

***

<br />

### Page 4 onwards

**Contamination screening.** The number of sequences flagged by FCS-GX for each haplotype (entries in its action report), followed by the blob plot of each haplotype.

**Alignments info.** Alignment plots between haplotypes or another assemblies/species (e.g. D-GENIES or SyRI), if provided.

**Data profile.** The read data used for the assembly, as given by the user: the amount in Gbp for each data type and the coverage it represents over the largest haplotype. Below are the GenomeScope and Smudgeplot plots.

**Pipelines.** Free-text description of the assembly and curation methods (tools, versions and important parameters), provided by the user.

**End section.** Submitter name and affiliation (provided by the user), the Report ID, and the date and time the report was made. All the values shown in the report are also stored inside the PDF as metadata. The Report ID is computed from them, so any change to the content gives a different ID.
