**We provide different options to produce the EAR:**

The key piece is the `make_EAR.py` script. This program, available in the repo's scripts folder (it's also available on Galaxy, see below) takes inputs from a YAML file, from command-line flags, or from both:
- **YAML file**: fill in [EAR_basic_template.yaml](https://github.com/ERGA-consortium/EARs/blob/main/scripts/EAR_basic_template.yaml) and pass it with `--yaml`.
- **Flags**: every YAML field has a flag of the same name (run `python scripts/make_EAR.py --help` to see them all), so no YAML file is needed.
- **Both**: flags override the YAML values. This is handy to reuse a YAML file and change a single value, e.g. the curation notes.

A few rules apply in every case:
- **Mandatory inputs**: the species name, the observed haploid number, and the gfastats `--nstar-report` and BUSCO (or compleasm) results of at least one haplotype. Everything else is optional for generyting the report PDF; anything left empty, written as `NA`, or left with its `<Insert ...>` placeholder shows as NA in the report.
- **Haplotypes**: up to four (hap1 to hap4; a primary/alternate pair is hap1 and hap2). In the YAML file, each haplotype has its own block. With command-line flags, give one value per haplotype separated by commas, in hap order, and leave a position empty to skip it: `--fcs_gx ',h2_fcs.txt'` gives FCS-GX results only for hap2.
- **Free text**: `PIPELINE` and `curation_notes` take text in quotes, or the path to a `.txt` file, which keeps its line breaks.
- **Several alignment plots**: separate them with commas, e.g. `--alignment_png dgenies.png,syri.svg`. In the YAML file, write them as one text in quotes (`alignment_png: "dgenies.png,syri.svg"`).
- **Merqury or MerquryFK**: give the output folder, the files one by one (any file names, e.g. downloaded from Galaxy), or both. A file given directly replaces the one found in the folder.
- **Plots** can be PNG or SVG. By default they are compressed to keep the PDF small; `--no_image_compression` embeds them as provided but should be avoided if possible.
- **Paths**: relative paths are read from the folder you run the command in. When in doubt, use full paths.
- **Output**: the PDF is written in the folder you run the command in, named `<ToLID>_EAR.pdf` (or `<Species>_<date>_<time>_EAR.pdf` without a ToLID), together with a log file `EAR_<date>_<time>.log` listing every warning. If something mandatory is missing or a file can't be used, no report is made and the log explains why.

<br />


### Option A: With all the results finished, complete the YAML file and run the script to get the PDF

If you have the required results, complete the YAML file (take a look at [EAR_basic_template.yaml](https://github.com/ERGA-consortium/EARs/blob/main/scripts/EAR_basic_template.yaml)) and run `make_EAR.py`. We recommend installing the provided conda environment to handle the program's requirements easily.

```bash
# Clone this repository to obtain all the required files
git clone --depth=1 --branch=main https://github.com/ERGA-consortium/EARs.git

# Create and activate the EAR environment to run the script
conda env create -f EARs/scripts/EAR_env.yml
conda activate EAR_env

# Fill in the YAML file for your species: copy the template and, using a text editor,
# add the values and paths of your species and the assembly process
cp EARs/scripts/EAR_basic_template.yaml mySpecies_EAR.yaml

# Run the script to obtain the EAR PDF
python EARs/scripts/make_EAR.py --yaml mySpecies_EAR.yaml
```

<br />

### Option B: Use flags only, without a YAML file

```bash
python EARs/scripts/make_EAR.py --species 'Homo sapiens' --obs_haploid_num 23 \
    --gfastats_nstar h1_stats.txt,h2_stats.txt \
    --busco_short h1_busco.txt,h2_busco.txt \
    --merqury_folder merqury/ \
    --DATA 'HiFi:95.2,Hi-C:160.4' --obs_ploidy 2 \
    --PIPELINE 'hifiasm 0.25 Hi-C mode, YaHS default'
```

<br />

### Option C: Combine a YAML file and flags

Flags override the values in the YAML file, e.g. to replace the curation notes with the content of a text file:

```bash
python EARs/scripts/make_EAR.py --yaml mySpecies_EAR.yaml --curation_notes notes.txt
```

<br />

### Option D: Run most of the analysis in Snakemake to produce a filled YAML, and run the script to get the pdf

Using the [snakemake-based tool GEP2](https://github.com/diegomics/GEP2), you can run all the analysis in one take and obtain the YAML file to run the `make_EAR.py` script with minimal manual inputs (before running the script, **you would only need to, pass flags to the script or edit the YAML file, to enter missing information like name and affiliation, contact map link, curation notes...**). Remember to run GEP2 with `EAR_YAML: on` in the contro_panel config.

<br />


### Option E: With all the results finished, add the required files on the Galaxy built-in tool to get the pdf

If you have all your results files in Galaxy, run the [built-in tool](https://usegalaxy.eu/?tool_id=toolshed.g2.bx.psu.edu%2Frepos%2Fbgruening%2Ferga_ear%2Fmake_ear%2F24.10.15%2Bgalaxy0&version=latest) to produce the EAR pdf.

If you are not already using Galaxy, you will need to [create a Galaxy account](https://usegalaxy.eu/login/start?redirect=None) and upload all the required results asked in the [built-in tool](https://usegalaxy.eu/?tool_id=toolshed.g2.bx.psu.edu%2Frepos%2Fbgruening%2Ferga_ear%2Fmake_ear%2F24.10.15%2Bgalaxy0&version=latest) to produce the EAR pdf.

<br />

### Option F: Produce all the results on Galaxy and get the pdf

If you are not already using Galaxy, you will need to [create a Galaxy account](https://usegalaxy.eu/login/start?redirect=None) (with enough space, you can [request the necessary quota for your project](https://docs.google.com/forms/d/e/1FAIpQLSf9w2MOS6KOlu9XdhRSDqWnCDkzoVBqHJ3zH_My4p8D8ZgkIQ/viewform)) and upload your curated assemblies and WGS accurate reads for Kmer database creation to run the [Galaxy ERGA Assembly Review (EAR) Analysis + Report workflow](https://workflowhub.org/workflows/2425). This workflow will run genomescope, gfastats, busco, merqury, blobtools, etc.
