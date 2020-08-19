The Tourmaline workflow consists of assessing and setting up your inputs and parameters (Setup), then running the workflow (Run). This section gives an overview of the logic of each step in the workflow.

## Setup

Before starting any bioinformatics workflow, it is important to assess your data and metadata and format them for the workflow. The questions below can help determine the best parameters for processing and to be able to evaluate the success of your completed workflow.

### Assess your data

#### Amplicon locus

* What is the locus being amplified, and what are the primer sequences?
* How much sequence variation is expected for this locus (and primer sites) and dataset?
* Is the expected sequence variation enough to answer my question?
* What is the expected amplicon size for this locus and dataset?

#### Sequence data

* What type and length of sequencing was used? (e.g., MiSeq 2x150bp)
* Were all my samples sequenced in the same sequencing run? (Rule `check_illumina_run` will check for this.)
* Do I have long enough sequening to do paired-end analysis, or do I have to do single-end analysis only?
* Has the relevant sequence pre-processing been done already: Demultiplexing? Quality filtering and/or trimming? Primer removal? FastQC/MultiQC profiling before and/or after filtering/trimming? *Note on quality trimming: If you plan on using DADA2 for denoising, the developers recommend no quality trimming be done before running, as it confuses the error profiling algorithm of DADA2. Quality filtering (complete removal of erroneous sequences) is still advisable.*

#### Sample set and metadata

* Is my metadata file complete? Are the relevant parameters of my dataset present as numeric or categorical variables?
* Do I have enough samples in each group of key metadata categories to determine an effect?

### Format your input and configuration files

**Commands: ad hoc formatting and pre-processing (see section "Commands > Helper scripts")**

**Output: metadata, FASTQ and FASTQ manifest, and reference sequences and taxonomy files formatted for QIIME 2 import; config.yaml file edited; Snakefile symlink set**

#### Metadata

* Format metadata file for QIIME 2. See [Metadata in QIIME 2](https://docs.qiime2.org/2020.6/tutorials/metadata/), the [EMP Metadata Guide](http://www.earthmicrobiome.org/protocols-and-standards/metadata-guide/), and [QIIMP](https://qiita.ucsd.edu/iframe/?iframe=qiimp) for help formatting your metadata.

#### Sequence data

* Demultiplex sequence data in .fastq.gz format. For most datasets, with the notable exception of EMP-formatted multiplexed sequence data, the sequences should be demultiplexed before importing. See the [QIIME 2 Docs](https://docs.qiime2.org/2020.6/tutorials/importing/) for more information. 
* List .fastq.gz files in a QIIME 2 FASTQ manifest .tsv file. See [QIIME 2 Docs](https://docs.qiime2.org/2020.6/tutorials/importing/#fastq-manifest-formats) from QIIME 2 for instructions for creating this file.

#### Reference sequences and taxonomy

* Make sure reference sequences and taxonomy are properly formatted for QIIME 2.

#### Config file

* Update your config file with the file paths and parameters you want to use.

#### Snakefile

* Set the symbolic link for the Snakefile corresponding to your operating system (Mac or Linux).

## Run

Now we are ready to start running Tourmaline commands using `snakemake`. In the file paths below, **`{method}`** is one of:

* **`dada2-se`** (single-end DADA2)
* **`dada2-pe`** (paired-end DADA2)
* **`deblur-se`** (single-end Deblur)

### Import data

**Command: `snakemake {method}_denoise`**

**Output: `01-imported`**

Import sequence data and metadata for QIIME 2 processing. The commands that import these files assume that the files are already formatted for QIIME 2. Once they are properly formatted, running the first step of the Tourmaline workflow (e.g., `snakemake dada2_pe_denoise`) will import them and place the output .qza files in their proper locations. If the .qza files already exist, placing those files or symbolic links to them in their proper locations will cause Snakemake to skip the import step for those files.

The following data files will be imported as QIIME 2 artifacts (.qza):

* Amplicon sequence data
* Reference sequence data
* Metadata

### Denoising

**Command: `snakemake {method}_denoise`**

**Output: `02-output-{method}/00-table-repseqs`**

This step will denoise amplicon data using DADA2 or Deblur to generate ASV (amplicon sequence variant) feature tables and representative sequences. Paired-end mode is available for DADA2 if sequence and amplicon lengths permit. The primary output files are:

* Tables are BIOM files packaged as .qza files
* Representative sequences are FASTA files packaged as .qza files

Additional table summary files are also produced:

* Table summary of features and samples as text files
* Table summary as QIIME 2 visualization (.qzv)
* Representative sequence summary as text files
* Representative sequence summary as QIIME 2 visualization (.qzv)

Before proceeding with the workflow, perform quality control of output tables and representative sequences using the summary files. Manually evaluate output files to determine subsampling (rarefaction) depth, decide if denoising parameters need to be changed, or if output need to be filtered. These QC results will also go into the HTML report later.

* Inspect the summaries of feature tables and representative sequences.
* View the table summary (text or .qzv) to determine appropriate rarefaction depth.
* View the representative sequences summary (text or .qzv) to determine length distribution of sequences.

### Representative sequence curation

**Command: `snakemake {method}_diversity`**

**Output: `02-output-{method}/01-alignment-tree-taxonomy`**

This step will generate a phylogenetic tree of representative sequences (after building a multiple sequence alignment), and assign taxonomy (phylum, class, order, etc.) to each representative sequence. The primary output files are:

* Phylogenetic tree of representative sequences as .qza file
* Taxonomy of representative sequences as .qza file

### Core diversity analyses

**Command: `snakemake {method}_diversity`**

**Output: `02-output-{method}/02-tax-diversity`; `../03-alpha-diversity`; `../04-beta-diversity`**

This step carries out diversity analyses of the feature table. Before running, consult the table summary and run alpha rarefaction to decide on a rarefaction depth. Running this step will do the major alpha/beta diversity analyses and taxonomy summary. The primary output files are:

* Taxonomy barplot as .qzv file
* Alpha diversity: alpha rarefaction as .qzv file, diversity metrics (evenness, Shannon, Faith's PD, observed sequences) as .qza files, alpha group significance as .qzv files
* Beta diversity: distance matrices (un/weighted UniFrac, Bray-Curtis, Jaccard) as .qza files, principal coordinates as .qza files, Emperor plots as .qzv files, beta group significance as .qzv file

### Report

**Command: `snakemake {method}_report`**

**Output: `03-reports/report_{method}.html`**

This step will generate an HTML report with a summary of your metadata and outputs, with links to web-viewable QIIME 2 visualization files. The primary output files are:

* Metadata summary as Markdown file
* Report as Markdown file
* Report at HTML file

After completing processing and core analyses, determine if the results make sense by asking the following questions:

* How many sequences did I start with, and how many are left after denoising?
* Are the representative sequences of similar length or of very different lengths?
* Do the sequence alignment and tree look reasonable?
* Do samples cluster in an expected way in PCoA space?
* Do the taxonomic profiles match expected taxonomic compositions?

