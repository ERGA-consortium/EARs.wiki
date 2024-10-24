### Once you have your EAR, to request a formal review of your species' assembly, follow the procedure detailed below:

<br />

### 1.
**Fork** the `ERGA-consortium/EARs` repo (only the main branch is necessary)

![](https://github.com/ERGA-consortium/EARs/blob/main/misc/wiki/starting_rev_01_a.png)
<br />

---

![](https://github.com/ERGA-consortium/EARs/blob/main/misc/wiki/starting_rev_01_b.png)

<br />
<br />

---

### 2.
Now on `YOUR_ID/EARs` repo, **enter** the _Assembly_Reports_ folder 

![](https://github.com/ERGA-consortium/EARs/blob/main/misc/wiki/starting_rev_02_a.png)
<br />

---

![](https://github.com/ERGA-consortium/EARs/blob/main/misc/wiki/starting_rev_02_b.png)

<br />
<br />

---

### 3.
**Prepare** a folder and subfolder with your species name and ToLID, respectively, to place your EAR pdf, i.e., _**Species_name/ToLID/ToLID_EAR.pdf**_

![](https://github.com/ERGA-consortium/EARs/blob/main/misc/wiki/starting_rev_03.png)

<br />
<br />

---

### 4.
**Upload** the folders with the EAR pdf **into** the **_Assembly_Reports_** folder of `YOUR_ID/EARs` repo (the resulting file will be inside the Assembly_Reports folder, e.g., _Assembly_Reports/Caretta_caretta/rCarCar2/rCarCar2_EAR.pdf_).

![](https://github.com/ERGA-consortium/EARs/blob/main/misc/wiki/starting_rev_04_a.png)
<br />

---

![](https://github.com/ERGA-consortium/EARs/blob/main/misc/wiki/starting_rev_04_b.png)
<br />

---

**Commit** the changes to a **new branch** specific to this species EAR (e.g., myToLID_EAR_branch. See example below).

**Important!** If you want to submit more than one species, you must have one branch per each.

![](https://github.com/ERGA-consortium/EARs/blob/main/misc/wiki/starting_rev_04_c.png)

<br />
<br />

---

### 5.
Create a **Pull Request from** `repo: YOUR_ID/EARs | branch: myToLID_EAR_branch` **to** `repo: ERGA-consortium/EARs | branch: main`

A template should appear in the **Pull Request description** for you to **complete all the fields** (valid projects are ERGA-BGE, ERGA-Pilot and ERGA-Community).

![](https://github.com/ERGA-consortium/EARs/blob/main/misc/wiki/starting_rev_05.png)

<br />
<br />

---

### 6.
**When the Pull Request is placed, the reviewing process starts. A reviewer will be assigned, and all the communications will happen inside the same Pull Request chat. Like in every other working space, we follow the [ERGA Code of Conduct](https://www.erga-biodiversity.eu/_files/ugd/e31d74_5ce6c6aba0314a1da8f6d1cb17a078a7.pdf?index=true) during the reviewing process.**

<br />


### Outcome
:white_check_mark: If everything looks good, the assembly will be approved to be [uploaded to ENA](https://github.com/ERGA-consortium/ERGA-submission) under the ERGA project umbrella, and the EAR will now be part of the stable ERGA repository of assembly reports.

<br />

:x: If the reviewer thinks something should be clarified, addressed or corrected, it will be requested through the communication channel opened during the Pull Request. Notice that, unless it is explicitly required, **another Pull Request should NOT be opened to update the PDF**. Any updates on the PDF should be done in the `repo: YOUR_ID/EARs | branch: myToLID_EAR_branch`, and they will be automatically translated to the current Pull Request.
