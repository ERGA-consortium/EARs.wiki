### Quick overview:

**Using the assembly and curation info, and the final curated assembly metrics and analysis, the ERGA Assembly Report pdf can be generated.**

![](https://github.com/ERGA-consortium/EARs/blob/main/misc/generating_EAR.png)

<br />
<br />

**The pdf must be uploaded to the ERGA GitHub repo via a Pull Request to start the review process.**

![](https://github.com/ERGA-consortium/EARs/blob/main/misc/reviewing_workflow.png)

<br />

***

### Which results are needed for generating the EAR?
All results refer to the **final (curated)** assembly, with one set per haplotype (hap1, hap2, ...; a primary/alternate pair is also called hap1 and hap2). They are listed in the [YAML template](https://github.com/ERGA-consortium/EARs/blob/main/scripts/EAR_basic_template.yaml). Mandatory items are marked; anything else can be left empty and shows as NA in the report. Plots can be PNG or SVG.

**Sample information**
- Species name (**mandatory**), ToLID, sample sex, submitter, affiliation and tag (e.g. `ERGA-BGE`).

**Assembly results, per haplotype**
- [gfastats](https://github.com/vgl-hub/gfastats) `--nstar-report` output (**mandatory**). The Galaxy tabular output works too.
- [BUSCO](https://gitlab.com/ezlab/busco) short summary or [compleasm](https://github.com/huangnengCSU/compleasm) `summary.txt` (**mandatory**).
- [Merqury](https://github.com/marbl/merqury) or [MerquryFK](https://github.com/thegenemyers/MERQURY.FK) output folder of one run covering all haplotypes: QV, k-mer completeness, k-mer spectra plots, and the copy-number histograms used for the k-mer false duplications. MerquryFK keeps those histograms only when run with `-k`.
- [FCS-GX](https://github.com/ncbi/fcs) action report, for contamination screening.
- [BlobToolkit](https://github.com/blobtoolkit/blobtoolkit) blob plot.
- A link to the Hi-C contact map ([Pretext](https://github.com/wtsi-hpag/PretextMap)) uploaded to the cloud (e.g. Nextcloud, Google Drive, One Drive): the .pretext file or its folder (additional .mcool files for [HiGlass](https://github.com/higlass/higlass) are welcome). **Important**: the .pretext file should show [bedgraph tracks](https://github.com/sanger-tol/PretextGraph) such as telomeric signal, gaps and long-read coverage. A [HiRes](https://github.com/sanger-tol/PretextMap?tab=readme-ov-file#new-option-version-019) file can be useful too.

**Genome profiling**
- [GenomeScope](https://github.com/tbenavi1/genomescope2.0) linear plot and [Smudgeplot](https://github.com/KamilSJaron/smudgeplot) from your accurate WGS reads (recommended).

**Sequencing data**
- The read data used for the assembly, after filtering (if any): the amount in Gbp for each data type (several libraries of the same type should be added). The report derives the coverage from it.

**Curation information**
- Observed haploid number (**mandatory**), observed ploidy (needed for the coverage check) and observed sex.
- Notes about the curation, decontamination, presence of plastids or symbionts, and sample characteristics and quality (e.g. low input, pooled). They are shown as "Comments" in the report.
- Alignment plots between haplotypes or to other assemblies (e.g. [D-GENIES](https://github.com/genotoul-bioinfo/dgenies) or [SyRI](https://github.com/schneebergerlab/syri)), optional.

**Methods**
- Tools employed for assembly and curation, with version and key parameters (optional, but recommended).
