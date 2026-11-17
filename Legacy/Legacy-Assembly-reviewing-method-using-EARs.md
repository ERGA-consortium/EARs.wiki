> 📦 *This page is part of the **[Legacy](https://github.com/ERGA-consortium/EARs/wiki/Legacy)** wiki and is kept for reference.*

### Quick overview:

**Using the quality control results of 1) the final step of the assembly pipeline, 2) the curation process, and 3) the final curated assembly, the ERGA Assembly Report pdf can be generated.**

![](https://github.com/ERGA-consortium/EARs/blob/main/misc/generating_EAR.png)

<br />
<br />

**The pdf must be uploaded to the ERGA GitHub repo via a Pull Request to start the review process.**

![](https://github.com/ERGA-consortium/EARs/blob/main/misc/reviewing_workflow.png)

<br />

***

### Which results are needed for generating the EAR?
- [Genomescope](https://github.com/tbenavi1/genomescope2.0) (mandatory) and [Smudgeplot](https://github.com/KamilSJaron/smudgeplot) (optional) from your WGS accurate reads.
- [gfastats](https://github.com/vgl-hub/gfastats), [Merqury](https://github.com/marbl/merqury) and [BUSCO](https://gitlab.com/ezlab/busco) results for **complete** -pseudo-haplotypes (i.e., Hap1, Pri, collapsed, and also Hap2 if available) of the final **pre** and **post**-curation assembly steps.
- HiC contact maps for final **post**-curation -pseudo-haplotype(s) ([Pretext](https://github.com/wtsi-hpag/PretextMap) or [HiGlass](https://github.com/higlass/higlass)): a PNG snapshot and a link for the .pretext files or folder (additional .mcool files are welcome) uploaded to the cloud (e.g., Nextcloud, Genomeark, etc). **Important**: it is crucial that the .pretext file shows [bedgraph tracks](https://github.com/sanger-tol/PretextGraph) like telomeric signal, gaps, coverage, etc. Also, it can be useful to provide a [HiRes](https://github.com/sanger-tol/PretextMap?tab=readme-ov-file#new-option-version-019) file too.
- [Blobplot](https://github.com/DRL/blobtools) PNG snapshot for contamination screening for final **post**-curation -pseudo-haplotype(s).
- Notes (text) you have taken about the decontamination process, presence of plastids or symbionts, sample characteristics and quality, the curation process, observed haploid number, sex, etc.
- Data coverage
- Tools employed for assembly and curation, with version and key parameters used (optional, but recommended)
