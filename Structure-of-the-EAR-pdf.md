**Here, exemplified in an extremely fabricated way to show every possible alert, all the sections of the PDF report for a HiC-phased genome assembly counting two (pseudo)haplotypes are shown in detail.**

<br />

![](https://github.com/ERGA-consortium/EARs/blob/main/misc/Example_pdf_wiki_1.png)

**A.** Header section. The version of the script to generate the document is shown. Currently, only one tag is in use. Valid tags are: ERGA-BGE, ERGA-Pilot, and ERGA-Satellite.

**B.** Table showing Species' information. Class and Order are retrieved from GoaT based on the species name manually provided in the YAML file.

***

<br />

![](https://github.com/ERGA-consortium/EARs/blob/main/misc/Example_pdf_wiki_2.png)

**C.** Summary table with genome traits showing expected/observed values. Haploid size Expected is obtained from Genomescope2 result while the Observed is the total assembly size (Total bp. If more than one haplotype is available, the value corresponds to the largest). Expected haploid number is obtained from GoaT with its source while the Observed is derived from the Smudgeplot result (or Genomescope2, if the latter is unavailable). Expected Ploidy number is obtained from GoaT with its source, while the Observed is manually provided in the YAML file. The Expected sample sex is the one recorded for the sample, while the observed is the one found after the curation; both are manually provided in the YAML file.

**D.** EBP quality metric calculated for available haplotypes.

**E.** Automatic warnings based on the available assembly information and triggered by the EBP recommended thresholds. Most warnings are self-explanatory. Assembly length loss is calculated by comparing the pre and post-curation assembly. The flag based on 90% of the assembly in chromosomes is triggered when the Scaffold L90 is greater than the Observed Haploid number.

**F.** Curator notes are provided manually in the YAML file.

***

<br />

![](https://github.com/ERGA-consortium/EARs/blob/main/misc/Example_pdf_wiki_3.png)

.

***

<br />

![](https://github.com/ERGA-consortium/EARs/blob/main/misc/Example_pdf_wiki_4.png)

.

***

<br />

![](https://github.com/ERGA-consortium/EARs/blob/main/misc/Example_pdf_wiki_5.png)

.

***

<br />