### Important aspects to keep in mind:

- **Your task as a reviewer is to evaluate the assembly using _mainly_ the information available in the EAR.**

- **The reviewing process should not be time-consuming. We expect the assemblies reaching this point to be in good shape.**

- **The bottom line is that if the assembly meets the EBP Assembly Standards, considering the particularities of the case, and no errors are detected in the Hi-C contact map, it should be approved.**

- **You can request all the clarifications, updates and corrections you deem necessary. Be kind and remember that, like in every other working space, we follow the [ERGA Code of Conduct](https://www.erga-biodiversity.eu/_files/ugd/e31d74_5ce6c6aba0314a1da8f6d1cb17a078a7.pdf?index=true) during the reviewing process.**

- **It is the reviewer who decides the meaning of the metrics or flags shown in the report. Everything happens in the context of each particular assembly. For example, contamination or symbionts can lower k-mer completeness, and BUSCO scores can be misleading for lineages far from the BUSCO dataset, for polyploids, or for very repetitive genomes. The PDF report does not provide an approved status itself.**

- **The report guides the reviewer throughout the process and presents metrics and warning flags in a standardised way. Be prepared for edge cases or flags not being displayed: a value shown as NA is never checked. The PDF report is created by a code based on rules, but the rules are subject to refinement and exceptions, and the code can contain errors, so you must be vigilant.**

<br />

### Going through the EAR

In addition to what is explained in the [example structure of the EAR](https://github.com/ERGA-consortium/EARs/wiki/Structure-of-the-EAR-pdf), here you can find other details, in the order they appear in the PDF:

**Automatic pre-review:** Before the review starts, the EAR bot posts an "Automatic pre-review" comment in the PR. It reads the data stored in the PDF and compares the species, ToLID and project with the PR text. It also checks that the Hi-C links respond and that no required section is empty, and it lists the warning flags. The submitter must fix critical items before the review; warnings are for the supervisor and the reviewer to double-check.

**Header:** The version of the script that made the report, and the tags given by the submitter (e.g., the project the species belongs to).

**Species table:** The submitter provides the ToLID and the species name; a ToLID that is not in the ToLID registry stops the report. TaxID, Class and Order are retrieved from GoaT/NCBI. If there are no records of the species, the TaxID and the expected values come from the genus and are marked "(genus-level)".

**Genome Traits table:** Compares the expected values, from GoaT, with the observed ones:
- The observed haploid size is the total length of the largest haplotype.
- The submitter gives the observed haploid number, ploidy and sex.
- For the expected haploid number and ploidy, the GoaT source is shown: "direct" values were measured in the species itself, while "ancestor" values are inferred from related taxa and deserve less weight.
- The Sample Sex row compares the sex recorded for the sample (Expected) with the one observed in the assembly.

Differences raise flags (see below).

**EBP metrics summary:** For each haplotype, the EBP notation A.B.Qn, where:
- A = floor(log10(contig N50))
- B = floor(log10(scaffold N50))
- n = floor(QV)

For example, 6.7.Q43 means contig N50 ≥ 1 Mb, scaffold N50 ≥ 10 Mb and QV ≥ 43. `Qinf` means Merqury found no errors, and `QNA` that no QV was provided.

EBP writes "C" instead of a number when that level is chromosome-scale. The script can only estimate this, so it adds an "(estimated ...)" form next to the numeric one, e.g., `6.7.Q43 (estimated 6.C.Q43)`:
- Scaffold C: Scaffold L90 is at most the observed haploid number.
- Contig C: contig N50 reaches 90% of the mean chromosome size (observed haploid size ÷ observed haploid number).

The reviewer confirms the C with the Hi-C contact map. The reference standard is 6.C.Q40. For species with limited DNA, the EBP standards are 5.C.Q40 (below 100 ng of DNA) and 5.6.Q40 (below 1 ng). These cases should be stated in the curation notes; the report still checks them against 6.C.Q40.

**Flags:** Listed below the EBP metrics, each for the haplotype it concerns. The flags are designed to bring the attention of the reviewer to a specific point. Quickly double-check each one in the section it comes from.

Likely below the EBP recommended standards:
- QV value is less than 40
- Kmer completeness value is less than 90. When the k-mer tool was run on two assemblies, only their combined value is checked (e.g., hap1+hap2), since each haplotype alone lacks the other's heterozygous k-mers.
- BUSCO single copy value is less than 90%
- Kmer false duplications value is more than 5%
- Not 90% of assembly in chromosomes: Scaffold L90 is larger than the observed haploid number. This is a proxy. A small L90 doesn't prove that the scaffolds are chromosomes; the Hi-C map does.
- Contig N50 below EBP standard: below 1 Mb, the "6" of 6.C.Q40. When the mean chromosome is under ~1.1 Mb, the bar is lowered to 90% of the mean chromosome size and the flag says "(capped at chromosome scale)". For assemblies under a limited-DNA standard, this flag is expected.
- Coverage below the EBP recommendation per haplotype: HiFi >15x; ONT, including ultra-long, >25x; Hi-C (also Omni-C, Arima, Dovetail) >25x; Pore-C/CiFi >10x. It is only checked when the observed ploidy is given (see Data profile).

Different from expected:
- Observed haploid size (bp) has >20% difference with Expected
- Observed haploid number is different from Expected
- Observed ploidy is different from Expected
- Observed sex is different from Sample sex

Additional checks:
- BUSCO duplicated value is more than 5%
- More than 1000 gaps/Gbp

**Curator notes:** Free text from the submitter, shown as "Comments". The notes should help you understand the assembly process: for example, the curation done, why a flag is acceptable, contamination removed, chromosomes identified (e.g., sex chromosomes), and the EBP standard that applies when DNA was limited.

**Hi-C contact map temp link:** On the first page there is one link per haplotype to the Pretext contact map, either a file or a web folder. Hi-C maps must be analysed by downloading the .pretext file through the link, opening it (e.g., in PretextView) and walking the diagonal to spot issues. Unfortunately, the hyperlink is not accessible from within GitHub's PDF viewer, so you must download the PDF first. Please check the [Rapid Curation guide](https://gitlab.com/wtsi-grit/rapid-curation/-/blob/main/Interpreting_HiC_Maps_guide.pdf?ref_type=heads) if you need to refresh the interpretation of Hi-C contact maps.

**Quality metrics table:** One column per haplotype. The sources are:
- Contiguity values: gfastats, plus Gaps/Gbp.
- QV and k-mer completeness: Merqury or MerquryFK.
- K-mer false duplications (`Kmer dupl.`): Merqury's method. Among the k-mers whose read count marks them as single-copy (below 1.5 times the single-copy peak), it is the percentage found two or more times in the haplotype. It is NA when the k-mer copy-number histogram was not provided.
- BUSCO or compleasm. For compleasm, duplicated includes retrocopies and fragmented includes both of its fragmented classes, so the rows mean the same as for BUSCO.

Two lines below the table:
- The k-mer tool and, when it was run on two assemblies, their combined values, e.g., `Combined (hap1+hap2): QV 64.35, k-mer completeness 99.60%`.
- The BUSCO/compleasm version, mode, gene predictor and lineage. A warning is printed if these differ across haplotypes.

**K-mer spectra section:** The k-mer spectra plot of the assemblies, the copy-number plot of each haplotype, and the combined copy-number plot. The plots are not analysed automatically (only `Kmer dupl.` comes from the same counts), so the reviewer should check them for signs of issues. For example:
- Read k-mers missing from the assembly under the main peaks point to missing sequence.
- K-mers at the single-copy peak found two or more times point to false duplications.

**Contamination screening:** For each haplotype, the number of sequences flagged by FCS-GX (entries in its action report) and the blob plot. Neither is analysed automatically to raise flags. The reviewer should check them for signs of issues, also taking into consideration the curation notes. A count above 0, or contamination showing in a blob plot, is expected to be commented on in the curation notes.

**Alignments info:** Alignment plots provided by the submitter, e.g., D-GENIES dot plots or SyRI between haplotypes or against a related assembly. They are not analysed automatically. Large differences should be supported by the Hi-C map or explained in the curation notes.

**Data profile:** One line per data type, with the read amount and the coverage it gives over the observed haploid size, e.g., `HiFi: 55.80 Gbp (16.6x)`:
- This coverage is for the whole sample. For the EBP check it is divided by the observed ploidy: 16.6x in a diploid is 8.3x per haplotype, below the HiFi recommendation of >15x, so it is flagged.
- Data types without an EBP recommendation (e.g., Illumina) show the amount only.
- Ultimately, it is the obtained quality of the assembly that determines whether the sequencing is deep enough.

The GenomeScope and Smudgeplot plots follow. Check that they agree with the observed ploidy and haploid size, since the size flag compares against GoaT, not GenomeScope.

**Pipelines section:** Tools and versions used for assembly and curation, as free text from the submitter, to give context to the overall process.

**Ending section:** The submitter, affiliation, Report ID, and date and time of creation. The Report ID is a fingerprint of the values shown in the report, without the date: the same content gives the same ID, and any changed value gives a new one. Use it to refer to the exact version you reviewed, and to see whether an updated PDF changed anything.

<br />

### The Pull Request space during reviewing

After finishing the curation, the researcher will produce the EAR pdf and open a Pull Request (PR) in the `ERGA-consortium/EARs` repo to get the assembly reviewed. From then on, the EAR bot (`@erga-ear-bot`) guides the process: it checks the PR, appoints a supervisor and finds a reviewer.

## 1.
When the PR is opened, the bot assigns a tag based on the ERGA project and runs an **automatic pre-review**: it reads the data stored inside the EAR pdf, compares it with the PR text and checks that no section of the report is missing. The result is posted as a table in the PR:

- ❌ **Critical items** stop the PR until the researcher fixes them, so a PR only reaches you once there are none.
- ⚠️ **Warnings** are for the supervisor and the reviewer to double-check.
- ℹ️ **Notes** are things the bot could not confirm by itself, such as whether the link to the Hi-C contact map opens the file.

The pre-review only checks that things are there, not whether they are good: it is a starting point for your review, not a replacement for it.

<br />

## 2.
Once the pre-review passes, the bot appoints one assignee, the **supervisor**, chosen among the supervisors from a different institution than the researcher. The task of the supervisor is to oversee the process, and they are the person to contact for any issue.

<br />

## 3.
Right after that, the bot picks a reviewer and asks in the PR if you agree to be _the_ reviewer of the EAR on this particular PR. Just above the question, it shows how you were picked: reviewers are active members from a different institution than the researcher, and the bot takes into account how many PRs each one is working on and how recently they reviewed.

Reply to that message with **Yes** or **No** on the first line of your comment, before the deadline written in the message (3 working days).

- If you can't do it, reply **No**: the bot thanks you and asks the next reviewer right away.
- If the deadline passes without an answer, the bot writes "Time is out!" and asks the next reviewer. A request that times out moves you up the list for the next one, so a **No** is always better than no answer.
- Any other reply gets an "Invalid confirmation!" message with the question again.

<br />

## 4.
Once you accept the request, you will be formally assigned as reviewer: your GitHub user will appear on the list of **Reviewers** for the PR on the top right of the webpage, and the bot confirms that it appointed you. The PR counts as one of your _Working PRs_ until it is merged. Here, your review process starts.

A supervisor can also assign you directly, without asking first. In that case, the bot writes that you were "assigned manually as the EAR reviewer" and no **Yes** is needed.

<br />

## 5.
To start, click on `Add your review`

<br />

## 6.
To find the EAR pdf, click the three dots `...` and select `View file`

<br />

## 7.
You can inspect the PDF from the browser, but to access the link with the HiC contact map, you must download it (unfortunately, the hyperlink is not accessible from within GitHub's PDF viewer).

<br />

## 8.
To write a message, e.g., asking for clarification, click `Review changes` and select the `Comment` type. You can write all the comments that you deem necessary. If you would like to request a correction on the EAR.pdf, leave a message selecting the `Request changes` type. You can request all the changes that you deem necessary. To approve the Assembly and leave a comment about it, select the `Approve` option.

When the researcher uploads a new version of the PDF, the bot runs the pre-review again on the new file and posts a new table in the PR.

If nobody comments, reviews or uploads a new PDF for 7 working days, the bot reminds the supervisor. After 4 weeks without activity, the PR gets the `STALLED` label (and `DELAYED` if the researcher hasn't answered). The bot only posts these reminders between 9:00 and 17:00 Berlin time on working days.

<br />

## 9.
Once you have approved the EAR, the bot thanks you and tells the researcher that they can prepare the submission to ENA after the supervisor's confirmation. The supervisor will check that there are no issues to merge the PR, and proceed with the merging once the final version of the EAR pdf is in.

<br />

## 10.
When the PR is merged, a new row with your name, the EAR's species name and the PR link will be added to the reviews list, a review will be added to your total count, and the PR is removed from your _Working PRs_. Having reviewed recently also makes you less likely to be asked again for about a month.
