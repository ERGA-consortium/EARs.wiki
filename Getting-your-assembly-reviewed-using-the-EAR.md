### Once you have your EAR, to request a formal review of your species' assembly, follow the procedure detailed below:

:warning: Your EAR must be made with `make_EAR.py` v26.11.10 or later, and you must upload the PDF **exactly as `make_EAR.py` wrote it**. The bot reads metadadata stored inside the PDF, and programs that re-save PDFs (Ghostscript, print to PDF, online compressors) remove it.

<br />

### 1.
**Fork** the `ERGA-consortium/EARs` repo (only the main branch is necessary)

<br />
<br />

---

### 2.
Now on `YOUR_ID/EARs` repo, **enter** the _Assembly_Reports_ folder 

<br />
<br />

---

### 3.
**Prepare** a folder and subfolder with your species name and ToLID, respectively, to place your EAR pdf, i.e., _**Species_name/ToLID/ToLID_EAR.pdf**_

<br />
<br />

---

### 4.
**Upload** the folders with the EAR pdf **into** the **_Assembly_Reports_** folder of `YOUR_ID/EARs` repo (the resulting file will be inside the Assembly_Reports folder, e.g., _Assembly_Reports/Caretta_caretta/rCarCar2/rCarCar2_EAR.pdf_).

<br />
<br />

---

**Commit** the changes to a **new branch** specific to this species EAR (e.g., myToLID_EAR_branch. See example below).

**Important!** If you want to submit more than one species, you must have one branch per each. Each Pull Request must contain only one EAR pdf: the bot stops a Pull Request that changes more than one file.

<br />
<br />

---

### 5.
Create a **Pull Request from** `repo: YOUR_ID/EARs | branch: myToLID_EAR_branch` **to** `repo: ERGA-consortium/EARs | branch: main`

A template should appear in the **Pull Request description** for you to **complete all the fields** (valid projects are ERGA-BGE, ERGA-Pilot, ERGA-Community, ERGA-CBP and ERGA-ATLASea).

Write the **Species** exactly as in your EAR: the bot compares it with the PDF and stops the Pull Request if they don't match. The **Affiliation** is used to pick a supervisor and a reviewer from other institutions.

<br />
<br />

---

### 6.
**When the Pull Request is placed, the EAR bot (`@erga-ear-bot`) welcomes you, adds the tag of your project and runs an automatic pre-review of your EAR:** it reads the metadadata stored inside the PDF, compares it with the Pull Request description and checks that no important sections of the report are missing. The result is posted as a table:

- ❌ **Critical items** must be fixed before the review can start. The bot adds the `ERROR!` tag to the Pull Request.
- ⚠️ **Warnings** and ℹ️ **notes** don't stop the review: they are for the supervisor and the reviewer to double-check.

To fix something in the description, edit your first message (click the three dots `...` in its top right corner). To fix something in the EAR, make a new PDF and upload it to the same branch. The bot checks again automatically and removes the `ERROR!` tag when everything is fine.

**Once the pre-review passes, the bot assigns a supervisor and asks a reviewer, and the reviewing process starts. All the communications will happen inside the same Pull Request chat. Like in every other working space, we follow the [ERGA Code of Conduct](https://www.erga-biodiversity.eu/_files/ugd/e31d74_5ce6c6aba0314a1da8f6d1cb17a078a7.pdf?index=true) during the reviewing process.**

Please answer the requests of the reviewer and the supervisor in the Pull Request. If you don't comment or upload a new PDF for 4 weeks, the Pull Request gets the `DELAYED` tag.

<br />


### Outcome
:white_check_mark: If everything looks good, the reviewer approves the EAR and the bot tells you that, after the supervisor's confirmation, you can start the [submission to ENA](https://github.com/ERGA-consortium/ERGA-submission) under the ERGA project umbrella. Make sure that the fasta file you upload is generated from the final reviewed version of the assembly. When the Pull Request is merged, the EAR will be part of the stable ERGA repository of assembly reports.

<br />

:x: If the reviewer thinks something should be clarified, addressed or corrected, it will be requested through the communication channel opened during the Pull Request. Notice that, unless it is explicitly required, **another Pull Request should NOT be opened to update the PDF**. Any updates on the PDF should be done in the `repo: YOUR_ID/EARs | branch: myToLID_EAR_branch`, and they will be automatically translated to the current Pull Request, where the bot runs the pre-review again on the new PDF.

<br />

### Updating an approved EAR

If you need to update an EAR after its Pull Request was merged, open a new Pull Request that replaces the PDF in the same folder and with the same file name. The bot will tag it as `EAR-UPDATE` and a supervisor will handle it.

<br />

### BGE contig-level assembly

For the BGE project, if the data are not good enough to produce a high-quality chromosome-level assembly, you may submit an EAR for project-reporting purposes that will not be assessed by reviewers.

In this case, proceed as follows. For example, if you only achieved a contig-level assembly:

- Complete the SAMPLE INFORMATION, SEQUENCING DATA, and GENOME PROFILING DATA sections as usual.
- ASSEMBLY DATA section: complete one block per assembly (`hap1`, ...) with the results of the contig-level assembly: `gfastats_nstar` and `busco_short` (both mandatory), and `merqury_folder`. Leave `pretext_temp_link` empty `""`.
- It is highly advisable to run decontamination tools (FCS-GX, BlobToolKit) to provide additional context. Add the paths to `fcs_gx` and `blobplot`, otherwise, leave them empty `""`.
- In the METHODS DATA section (`PIPELINE`), describe the assembly as far as you reached.
- Complete the CURATION NOTES (`NOTES`) with the information that you have (`obs_haploid_num` is mandatory).

:warning: **IMPORTANT when submitting this contig-level EAR to the Github repo:** When opening a PR, **do not use the template fields** (ToLID, Species, Project, Affiliation). Instead, **leave the body empty** or just add an explanation of this particular case in a couple of sentences. The bot will answer that the description is empty or that a field is missing, and add the `ERROR!` tag: this is expected. It prevents the bot from picking up the PR in the usual way, and the case will be handled by a supervisor.
