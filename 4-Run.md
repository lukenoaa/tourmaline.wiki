*STILL NEEDS UPDATES TO INCLUDE FILTERING*

## Run Snakemake

Now we are ready to start running Tourmaline commands using the `snakemake` command. In the file paths below, `{method}` is one of:

* `dada2-se` – single-end DADA2
* `dada2-pe` – paired-end DADA2
* `deblur-se` – single-end Deblur

and `{filter}` is one of:

* `unfiltered` – no filtering of representative sequences and feature tables 
* `filtered` – filtering of representative sequences and feature tables by taxonomy and/or feature ID

### Import data + Denoise

```
snakemake dada2_pe_denoise
# or dada2_se_denoise or deblur_se_denoise
```

#### Step: Import data

#### Output: `01-imported`

Import sequence data and metadata for QIIME 2 processing. The commands that import these files assume that the files are already formatted for QIIME 2. Once they are properly formatted, running the first step of the Tourmaline workflow (e.g., `snakemake dada2_pe_denoise`) will import them and place the output .qza files in their proper locations. If the .qza files already exist, placing those files or symbolic links to them in their proper locations will cause Snakemake to skip the import step for those files.

The following data files will be imported to create output QIIME 2 artifacts (.qza):

* Amplicon sequence data (.qza)
* Reference sequence data (.qza)

#### Step: Denoise

#### Output: `02-output-{method}/00-table-repseqs`

Denoise amplicon data using DADA2 or Deblur to generate ASV (amplicon sequence variant) feature tables and representative sequences. Paired-end mode is available for DADA2 if sequence and amplicon lengths permit. 

The primary output files are:

* Tables are BIOM files packaged as .qza files
* Representative sequences are FASTA files packaged as .qza files

Additional table summary files are also produced:

* Table summary of features and samples as text files
* Table summary as QIIME 2 visualization (.qzv)
* Representative sequence summary as text files
* Representative sequence summary as QIIME 2 visualization (.qzv)

**Before you proceed:** Perform quality control of output tables and representative sequences using the summary files. Manually evaluate output files to determine subsampling (rarefaction) depth, decide if denoising parameters need to be changed, or if output need to be filtered. These QC results will also go into the HTML report later.

* Inspect the summaries of feature tables and representative sequences.
* View the table summary (text or .qzv) to determine appropriate rarefaction depth.
* View the representative sequences summary (text or .qzv) to determine length distribution of sequences.

### Representative sequence curation + Core diversity analyses

```
snakemake dada2_pe_diversity
# or dada2_se_diversity or deblur_se_diversity
```

#### Step: Representative sequence curation

#### Output: `02-output-{method}/01-alignment-tree-taxonomy`

Generate a phylogenetic tree of representative sequences (after building a multiple sequence alignment), and assign taxonomy (phylum, class, order, etc.) to each representative sequence.

The primary output files are:

* Alignment of representative sequences as .qza file
* Phylogenetic tree of representative sequences as .qza file
* Taxonomy of representative sequences as .qza file
* Properties of representative sequences (length, gaps, outliers, taxonomy) as .csv and .pdf files

#### Step: Core diversity analyses

#### Output: `02-output-{method}/02-tax-diversity`; `../03-alpha-diversity`; `../04-beta-diversity`

Diversity analyses of the feature table. Before running, consult the table summary and run alpha rarefaction to decide on a rarefaction depth. Running this step will do the major alpha/beta diversity analyses and taxonomy summary.

The primary output files are:

* Taxonomy barplot as .qzv file
* Alpha diversity: alpha rarefaction as .qzv file, diversity metrics (evenness, Shannon, Faith's PD, observed sequences) as .qza files, alpha group significance as .qzv files
* Beta diversity: distance matrices (un/weighted UniFrac, Bray-Curtis, Jaccard) as .qza files, principal coordinates as .qza files, Emperor plots as .qzv files, beta group significance as .qzv file

### Report

```
snakemake dada2_pe_report
# or dada2_se_report or deblur_se_report
```

#### Step: Report

#### Output: `03-reports/report_{method}.html`

Generate an HTML report with a summary of your metadata and outputs, with links to web-viewable QIIME 2 visualization files.

The primary output files are:

* Metadata summary as Markdown file
* Report as Markdown file
* Report at HTML file

### Filter and repeat

Filter your biom table and representative sequences to remove unwanted sequences. For example, if your amplicon is 16S rRNA, you may want to filter out chloroplast/mitochondria sequences. You should keep the same filenames so that Snakemake will recognize them; you can save the old versions with different names if you don't want to overwrite them.

## Check the output

After completing denoising and core diversity analyses, determine if the results make sense by asking the following questions:

* How many sequences did I start with, and how many are left after denoising?
* Are the representative sequences of similar length or of very different lengths?
* Do the sequence alignment and tree look reasonable?
* Do samples cluster in an expected way in PCoA space?
* Do the taxonomic profiles match expected taxonomic compositions?

## Snakemake tips

#### Rules

Snakemake works by executing rules, defined in the `Snakefile`. Rules specify commands and outputs but most critically inputs, which dictate which other rules must be run beforehand to generate those inputs. By defining pseudo-rules at the beginning of the `Snakefile`, we can specify desired endpoint targets as "inputs" that force execution of the whole workflow or just part of it. When a Snakemake command is run, only those rules that need to be executed to produce the requested target will be run. Before proceeding, you should familiarize yourself with Snakemake using the [documentation](https://snakemake.readthedocs.io) or follow the tutorial [here](https://github.com/cuttlefishh/tutorials/tree/master/snakemake) to create your own simple Snakemake workflow and understand how it works.

#### Dry run and print shell commands

To see which jobs (rules) and commands will be run by the workflow, use the options `--dryrun` and `--printshellcmds`, respectively. `--dryrun` will prevent the workflow from being executed. `--printshellcmds` can be used with our without `--dryrun`:

```
snakemake dada2_pe_denoise --dryrun --printshellcmds
```

#### Cleanup metadata for file

If a file is being regenerated when you think it shouldn't be, or a symbolic link is not being recognized, it might help to cleanup the metadata of that file. Cleaning up the metadata means that snakemake removes any tracked version info, and any marks that files are incomplete. Do do this, run:

```
snakemake --cleanup-metadata <filenames>
```

#### Directed Acyclic Graph (DAG)

Snakemake provides the command option `--dag` to generate a directed acyclic graph (DAG) of the jobs (rules) that will be run. The DAG is basically a graph that shows the flow and order of rules to reach your desired target. For example, to get a graph (PNG file) of the rules run when setting the rule `snakemake dada2_pe_denoise` as your target, run this command:

```
snakemake dada2_pe_denoise --dag | dot -Tpng > dag.png
```


