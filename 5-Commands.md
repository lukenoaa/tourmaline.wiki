#### Run Snakemake

Now you are ready to test Snakemake. You might start with the DADA2 paired-end workflow. From your directory `$HOME/workshop-2019.11/tourmaline-test`, run Snakemake with the Denoise rule as the target:

```
snakemake dada2_pe_denoise
```

If that works, try the next target rule in the DADA2 paired-end workflow, the Diversity rule:

```
snakemake dada2_pe_diversity
```

Finally, try the Report rule:

```
snakemake dada2_pe_report
```

If any of the above commands don't work, read the error messages carefully, try to figure out what went wrong, and attempt to fix the offending file (often the file paths in your fastq manifest need to be changed). Example output from the above commands is found in the directory `example-output`.

You can also try DADA2 single-end. Deblur (command `snakemake deblur_se_denoise`) currently produces an error with the test data, but it should work with normal experimental data. 

<!--
BELOW DOES NOT FIX DEBLUR WITH TEST DATA -- STILL PRODUCES ERROR: IndexError:

deblur_min_reads: 1
deblur_min_size: 1
-->

If you want to use `tourmaline-test` to analyze your own data after testing, make sure to delete the output directories (`01-imported`, `02-denoised`, `03-repseqs`, `04-diversity`, `05-reports`) generated in the testing process.

### Helper scripts

Tourmaline comes with the following helper scripts in the `scripts` directory:

* `initialize_dir_from_existing_tourmaline_dir.sh` -- From the main directory of a newly cloned tourmaline directory, run this script to copy to config.yaml and Snakefile from an existing tourmaline directory, remove the test files, then copy the data files and symlinks from the existing tourmaline directory. Very useful when re-running an analysis on the same dataset. Simply clone a new copy of Tourmaline, then run this script to copy everything from the old Tourmaline directory to the new one, then make your desired changes to the parameters.
* `create_manifest_from_metadata.py` -- Given a metadata/mapping file and a fastq manifest file, generate paired-end and single-end manifest fastq files corresponding to the samples in the metadata/mapping file. This is useful if you want to use Tourmaline, which requires paired-end and/or single-end manifest files, but your data are not demultiplexed (e.g., they are in the "Earth Microbiome Project (EMP) protocol" format for paired-end reads, as described below).
* `create_manifest_from_fastq_directory.py` -- Create a fastq manifest file from a directory of fastq files. This script makes the following assumptions: the first characters after the sample names are "\_S[0-9]{1,3}""; only Lane 1 data is present ("\_L001"); R1 and R2 files are both present; and only one file (with suffix "\_001") is present for each of R1 and R2.
* `detect_amplicon_locus.py` -- Try to guess the amplicon locus of a fasta file based on the first four nucleotides. Used by rule `repseq_detect_amplicon_type`.
* `fastaLengths.pl` -- Calculate the length of every sequence in a fasta file. Used by rule `repseq_length_distribution`.
* `fastqc_per_base_sequence_quality_dropoff.py` -- Determine the position where median per base sequence quality drops below some fraction (default: 0.90) of its maximum value. This is useful for defining 3' truncation positions in DADA2 (trunc-len) and Deblur (trim-length). This script should be run separately for Read 1 and Read 2 fastqc/multiqc output.
* `snakefile_mac_to_linux.sh` -- From the main directory, run this script after making changes to `Snakefile_mac` to change Mac-specific commands to Linux-specific commands in `Snakefile_linux`. For advanced users only.

---

### Run Snakemake

Tourmaline steps covered in this section (logic described below):

* Step 1: Import data
* Step 2: Denoising
* Step 3: Representative sequence curation
* Step 4: Core diversity analyses
* Step 5: Quality control report

#### Rules

Snakemake works by executing rules, defined in the `Snakefile`. Rules specify commands and outputs but most critically inputs, which dictate which other rules must be run beforehand to generate those inputs. By defining pseudo-rules at the beginning of the `Snakefile`, we can specify desired endpoint targets as "inputs" that force execution of the whole workflow or just part of it. When a Snakemake command is run, only those rules that need to be executed to produce the requested target will be run. Before proceeding, you should familiarize yourself with Snakemake using the [documentation](https://snakemake.readthedocs.io) or follow the tutorial [here](https://github.com/cuttlefishh/tutorials/tree/master/snakemake) to create your own simple Snakemake workflow and understand how it works.

#### Directed Acyclic Graph (DAG)

Snakemake provides the command option `--dag` to generate a directed acyclic graph (DAG) of the jobs (rules) that will be run. The DAG is basically a graph that shows the flow and order of rules to reach your desired target. For example, to get a graph (PNG file) of the rules run when setting the rule `snakemake dada2_pe_denoise` as your target, run this command:

```
snakemake dada2_pe_denoise --dag | dot -Tpng > dag.png
```

#### Dry run and print shell commands

To see which jobs (rules) and commands will be run by the workflow, use the options `--dryrun` and `--printshellcmds`, respectively. `--dryrun` will prevent the workflow from being executed. `--printshellcmds` can be used with our without `--dryrun`:

```
snakemake dada2_pe_denoise --dryrun --printshellcmds
```

#### Tourmaline rules

Tourmaline provides Snakemake rules for Deblur (single-end) and DADA2 (single-end and paired-end). For each type of processing, the `denoise` rule imports data and runs denoising (steps 1 and 2); the `diversity` rule does representative sequence curation, core diversity analyses, and alpha and beta group significance and other tests (steps 3 and 4); and the `report` rule generates the QC report (step 5). Pausing after step 2 allows you to make changes before proceeding:

* Check the table summaries and representative sequence lengths to determine if Deblur or DADA2 parameters need to be modified. If so, you can rename the output directories and then rerun the `denoise` rule.
* View the table visualization to decide an appropriate subsampling (rarefaction) depth. Then modify the parameters `alpha_max_depth` and `core_sampling_depth` in `config.yaml`.
* Filter your biom table and representative sequences to remove unwanted sequences. For example, if your amplicon is 16S rRNA, you may want to filter out chloroplast/mitochondria sequences. You should keep the same filenames so that Snakemake will recognize them; you can save the old versions with different names if you don't want to overwrite them.

##### DADA2 (paired-end)

```
# steps 1-2
snakemake dada2_pe_denoise

# steps 3-4
snakemake dada2_pe_diversity

# step 5
snakemake dada2_pe_report
```

##### DADA2 (single-end)

```
# steps 1-2
snakemake dada2_se_denoise

# steps 3-4
snakemake dada2_se_diversity

# step 5
snakemake dada2_se_report
```

##### Deblur (single-end)

```
# steps 1-2
snakemake deblur_se_denoise

# steps 3-4
snakemake deblur_se_diversity

# step 5
snakemake deblur_se_report
```

That's it. Just run one of these commands and let Snakemake do its magic.