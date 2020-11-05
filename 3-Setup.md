## Clone the Tourmaline directory

*Download the Tourmaline directory and files.*

Every time you run Tourmaline on a new dataset—or with new parameters on the same dataset—you will clone (download) a fresh copy of the Tourmaline GitHub repository (directory and contents) to your computer. This allows Snakemake to run smoothly without having to account for previous inputs and outputs. If you don't want to save the output from a previous run, it is fine to delete the output and re-run the Tourmaline commands in the same directory.

Navigate to your project directory and clone the Tourmaline repository there. If using the Docker container, a good place to use as your project directory is `/data`:

```
cd /data # or your project directory
git clone https://github.com/aomlomics/tourmaline.git
```

Rename the `tourmaline` directory to something else before working in it. We recommend adding the name of the project (e.g., `tourmaline-test` or `tourmaline-myproject`) and/or the date (e.g., `tourmaline-test-YYYYMMDD`). For example:

```
mv tourmaline tourmaline-test
```

## Initialize from an existing Tourmaline directory

If you want to re-run Tourmaline on an existing dataset with a new set of parameters (and keep the output from your old parameters), you'll want to clone a fresh copy of the Tourmaline GitHub repository but then initialize it with all the parameters, files, and links you set up before. 

**Helper script to initialize Tourmaline directory**

After you clone a fresh copy of the Tourmaline GitHub repository, go inside that newly downloaded Tourmaline directory and run the script `initialize_dir_from_existing_tourmaline_dir.sh`. This will copy the `config.yaml` and `Snakefile` from an existing Tourmaline directory, remove the test files, then copy the data files and symlinks from the existing Tourmaline directory.

From the new Tourmaline top-level directory, run this:

```
scripts/initialize_dir_from_existing_tourmaline_dir.sh /path/to/tourmaline-existing
```

You may get error messages if some files don't exist, but it should have copied the files that were there. Check all the files. If everything looks good, you can breeze through the rest of the setup. You only need to make any new changes you want to the parameters in `config.yaml`.

## Snakefile

*Set the symbolic link for the Snakefile corresponding to your operating system (Mac or Linux).*

The Snakefile—named `Snakefile` and residing in the top-level directory—contains all the commands of the workflow. Tourmaline comes with Snakefiles for both Mac and Linux operating systems, which account for differences between commands on the two systems (e.g., md5/md5sum, gzcat/zcat).

Navigate back to your top-level Tourmaline directory and activate the Snakefile for your system by setting a symbolic link:

```
cd /path/to/tourmaline-test

# if you have a mac system
ln -s Snakefile_mac Snakefile

# if you have a linux system
ln -s Snakefile_linux Snakefile
```

You can see where your symbolic links point with the command `ls -l`. When you run Snakemake/Tourmaline, it will use whichever file `Snakefile` points to.

## Config file 

*Edit the config file to contain the file paths and parameters you want to use.*

The configuration file—named `config.yaml` and residing in the top-level directory—contains all of the parameters that are editable for a Tourmaline run. Always make sure the parameters are appropriate for your dataset. (Note: If you are comfortable editing Python code, it is possible to change more parameters by editing `Snakefile_mac` or `Snakefile_linux`, depending on your operating system.)

#### Test data

The configuration file `config.yaml` comes ready to run with the test data. Note: Because the sequencing depth of the test dataset is very low (1000 sequences per sample) and the sequences are long (2x300 bp; 269 and 268 bp after trimming primers) relative to the sequenced amplicon length (~316 bp), several of the parameters in the config file may not be appropriate for a normal run of Tourmaline. 

```
pcr_locus: 16S-EMP
pcr_primer_fwd: GTGYCAGCMGCCGCGGTAA
pcr_primer_rev: GGACTACNVGGGTWTCTAAT
dada2pe_trunc_len_f: 240
dada2pe_trunc_len_r: 190
dada2se_trunc_len: 240
deblur_trim_length: 240
classify_method: consensus-blast
exclude_terms: mitochondria,chloroplast,eukaryota
odseq_distance_metric: affine
odseq_bootstrap_replicates: 1000
odseq_threshold: 0.025
core_sampling_depth: 500
alpha_max_depth: 500
beta_group_column: region
report_theme: github
```

#### Your data

Edit the configuration file `config.yaml` to change PCR locus/primers, DADA2/Deblur parameters, rarefaction depth and possibly others parameters:

```
pcr_locus                  -> change to your PCR locus
pcr_primer_fwd             -> change to your forward primer (taxon-specific region only)
pcr_primer_rev             -> change to your reverse primer (taxon-specific region only)
dada2pe_trunc_len_f        -> change to maximize length but remove low quality ends
dada2pe_trunc_len_r        -> change to maximize length but remove low quality ends
dada2se_trunc_len          -> change to maximize length but remove low quality ends
deblur_trim_length         -> change to maximize length but remove low quality ends
classify_method            -> choose method from: consensus-blast, naive-bayes
exclude_terms              -> specify terms to find in taxonomy (case-insensitive) to filter out
odseq_distance_metric      -> choose metric from: linear, affine
odseq_bootstrap_replicates -> number of bootstrap replicates for odseq
odseq_threshold            -> threshold for bootstrap probability distribution
core_sampling_depth        -> increase to desired rarefaction depth
alpha_max_depth            -> increase to desired rarefaction depth
beta_group_column          -> choose a column in your metadata to test beta-diversity group significance
report_theme               -> choose theme from: github, gothic, newsprint, night, pixyll, whitey
```

**Helper script to choose sequence truncation lengths**

The script `fastqc_per_base_sequence_quality_dropoff.py` can be used to determine the position where median per base sequence quality drops below some fraction (default: 0.90) of its maximum value, which may be a good way to determine truncation (DADA2) and trim (Deblur) lengths. For example, the test parameters above were determined by running this script on the .fastq.gz test sequences in `00-data`, which have had 5' primer sequences removed.

```
scripts/fastqc_per_base_sequence_quality_dropoff.py \
--input /path/to/fastq/fastqc-R1/multiqc_data/mqc_fastqc_per_base_sequence_quality_plot_1.txt \
--cutoff 0.85
```

## Reference database

*Format reference sequences and taxonomy for QIIME 2, if not done already.*

Reference sequences and taxonomy are used by QIIME 2 to assign taxonomy to the representative sequences you get from DADA2 and Deblur. Any marker gene (amplicon locus) can be used with Tourmaline. The only requirement is that the reference sequence (.fasta) and taxonomy (.tsv) files are formatted for QIIME 2: the sequence IDs in the two files must match, and the taxonomy must have two tab-delimited columns where the second column is taxonomic levels delimited by semicolons. Here is what they should look like (shortened for simplicity):

`refseqs.fna`

```
>AB302407.1.2962
TCCGGTTGATCCTGCCGGACCCGACCGCTATCGGGGTAGGGCTAAGCCATGCGA
>KU725476.45629.48552
AGAGTTTGATCCTGGCTCAGGATGAACGCTGGCGGCATGCTTAACACATGCAAG
```

`reftax.tsv`

```
AF352532.1.1501	D_0__Bacteria;D_1__Patescibacteria;D_2__Parcubacteria;D_3__GW2011-GWA2-46-7
KM650414.1.1439	D_0__Bacteria;D_1__Firmicutes;D_2__Clostridia;D_3__Clostridiales
```

The reference sequence (.fasta) and taxonomy (.tsv) files, and their derived QIIME 2 archives (.qza), can be used for multiple studies and need only exist in one place on your computer. Therefore, it is best to store these files in a special directory for databases, then create symbolic links in the respective project subdirectories. For example, you could put your QIIME 2 databases in `~/databases/qiime2`.

When you run Snakemake, if you get an error like, "Missing input files for rule import_ref_seqs: 00-data/refseqs.fna", you can fix this either by placing the reference sequence (.fasta) and taxonomy (.tsv) files in `00-data` or by placing their derived QIIME 2 archives (.qza) in `01-imported`. You will do the latter below.

#### Test data

The small test dataset included with Tourmaline is a 16S rRNA amplicon dataset sequenced using the 515F-806R primers, so we will download a 16S+18S reference database trimmed to this region (Silva 138 SSURef NR99 515F/806R region sequences and taxonomy). Please note the citations and license for this dataset [here](https://docs.qiime2.org/2020.8/data-resources/#silva-16s-18s-rrna).

```
cd ~/databases/qiime2
wget https://data.qiime2.org/2020.8/common/silva-138-99-seqs-515-806.qza
wget https://data.qiime2.org/2020.8/common/silva-138-99-tax-515-806.qza
```

Now navigate to the directory `01-imported` inside your new Tourmaline directory:

```
cd /path/to/tourmaline-test/01-imported
```

Create symbolic links to the database files:

```
ln -s ~/databases/qiime2/silva-138-99-seqs-515-806.qza refseqs.qza
ln -s ~/databases/qiime2/silva-138-99-tax-515-806.qza reftax.qza
```

#### Your data

If you have reference sequence (.fasta or .fna) and taxonomy (.tsv) files, but not their derived QIIME 2 archives (.qza), place the former (as files or symbolic links) in `00-data` and Tourmaline will create the latter for you in `01-imported`. For example, if your Tourmaline directory is `/path/to/tourmaline-myproject` and your (QIIME 2 ready) reference sequences and taxonomy are in `~/databases/qiime2/16s`, you could create symbolic links them using the commands below:

```
cd /path/to/tourmaline-myproject/00-data
ln -s ~/databases/qiime2/16s/16s_refseqs.fna refseqs.fna
ln -s ~/databases/qiime2/16s/16s_reftax.tsv reftax.tsv
```

The first time you run Tourmaline with a given amplicon locus, the QIIME 2 archive files will be created. However, if you already have the QIIME 2 archive files or for future projects with that same amplicon locus, you can put these files in your databases directory and create symbolic links to them in `01-imported`, and Tourmaline will see these files and skip the step that creates them:

```
cd /path/to/tourmaline-myproject/01-imported
ln -s ~/databases/qiime2/16s/16s_refseqs.qza refseqs.qza
ln -s ~/databases/qiime2/16s/16s_reftax.qza reftax.qza
```

If you have a specific region extracted or a naive Bayes classifier created from a previous run, you can place these in `01-imported` also:

```
ln -s ~/databases/qiime2/16s/16s_refseqs_515f_806r.qza refseqs_extracted.qza
ln -s ~/databases/qiime2/16s/16s_classifier.qza classifier.qza
```

For Snakemake to work with these symbolic links, you may have to run `snakemake --cleanup-metadata <filenames>` on them first.

## Sequence files

*Demultiplex sequence data to per-sample .fastq.gz files.* 

Tourmaline supports amplicon sequence data that is already demultiplexed (FASTQ manifest format). While `qiime tools import` supports both ".fastq" and ".fastq.gz" formats, using ".fastq.gz" format is strongly recommended because it is 5x faster and minimizes disk usage. Hint: Gzipped files can be viewed using `zcat` and `zless`. See the [QIIME 2 Docs](https://docs.qiime2.org/2020.8/tutorials/importing/) for more information on importing and demultiplexing FASTQ files.

#### Test data

The test sequence data were subsampled to 1000 sequences per sample and are provided in `00-data`. They are already demultiplexed and in ".fastq.gz" format, and the file names match those in the FASTQ manifest files and metadata file.

#### Your data

You can delete the .fastq.gz files that came in directory `00-data`.

If your sequences are not already demultiplexed, you should demultiplex them yourself, then gzip the resulting per-sample FASTQ files.

If your sequences are in multiplexed EMP format, you can use the commands `qiime tools import` to import them as type `EMPPairedEndSequences`, then `qiime demux emp-paired` to demuliplex them. Then unzip the archives and merge the manifest files, taking care to change the second column to "absolute-filepath" and ensure the sample IDs match those in your metadata file. The included script `create_manifest_from_metadata.py` can help with this.

## FASTQ manifest files

*List .fastq.gz files in a QIIME 2 FASTQ manifest .tsv file.*

The FASTQ manifest files—named `manifest_se.csv` and `manifest_pe.csv` and found in `00-data`—tell QIIME 2 where to find your FASTQ files and what samples they correspond to. See [QIIME 2 Docs](https://docs.qiime2.org/2020.8/tutorials/importing/#fastq-manifest-formats) for more information on FASTQ manifest files.

#### Test data

To run the test data, unless you are using the Docker container, you must edit the manifest files to point to the absolute filepaths of the sequences in your local copy of `tourmaline` (which you renamed to `tourmaline-test`). For example, if the filepath of your project is `/Users/me/myproject`, these commands will set up the manifest files appropriately:

```
cd /Users/me/myproject/tourmaline-test/00-data
cat manifest_pe.csv | sed 's|/data/tourmaline|/Users/me/myproject/tourmaline-test|' > temp
mv temp manifest_pe.csv 
cat manifest_se.csv | sed 's|/data/tourmaline|/Users/me/myproject/tourmaline-test|' > temp
mv temp manifest_se.csv
```

If you are using the Docker container and you cloned Tourmaline into `/data`, you don't need to modify the manifest files!

#### Your data

Using the sample names in your metadata file and the absolute filepaths of the forward and reverse demultiplexed gzipped sequence files for each sample, create your FASTQ manifest file.

**Helper scripts to create FASTQ manifest files**

Two scripts are provided to help you create your FASTQ manifest files:

*create_manifest_from_fastq_directory.py* – Create a FASTQ manifest file from a directory of FASTQ files. This script makes the following assumptions: the first characters after the sample names are "\_S[0-9]{1,3}""; only Lane 1 data is present ("\_L001"); R1 and R2 files are both present; and only one file (with suffix "\_001") is present for each of R1 and R2.

```
scripts/create_manifest_from_fastq_directory.py /path/to/fastq \
00-data/manifest_pe.csv 00-data/manifest_se.csv
```

*match_manifest_to_metadata.py* – Given a metadata file and a FASTQ manifest file, generate two new manifest files (paired-end and single-end) corresponding to the samples in the metadata file. This can be useful if you demultiplexed from "Earth Microbiome Project (EMP) protocol" format for paired-end reads and unzipped the output to get the manifest file.

```
scripts/match_manifest_to_metadata.py 00-data/metadata.tsv /path/to/demux/data/MANIFEST \
00-data/manifest_pe.csv 00-data/manifest_se.csv
```

Another command that is very useful allows you to edit *manifest_pe.csv* to have all the correct values and then generate *manifest_se.csv* from it in a single step:

```
cat manifest_pe.csv | grep -v "reverse" > manifest_se.csv
```

## Metadata file

*Format metadata file for QIIME 2.*

The metadata file—named `metadata.tsv` and found in `00-data`—is a tab-delimited text file (e.g., exported from Excel) with samples as rows and metadata categories as columns. It is also known as the mapping file.

#### Test data

The metadata file that comes with Tourmaline is ready to go with the test data. It is complete, curated, and its sample names match the sample names in the FASTQ manifest file.

#### Your data

Your sample metadata should include basic sample information like `collection_timestamp`, `latitude`, and `longitude`, plus categories that describe treatment groups and environmental metadata relevant to your samples. It's important to have rich and complete sample metadata before you begin your analyses. Processing information is also part of your metadata and includes information about how the samples were sequenced.

Your metadata should ideally include all of the following columns. These will be included in your QC report:

* `project_name`
* `experiment_design_description`
* `target_gene`
* `target_subfragment`
* `pcr_primers`
* `pcr_primer_names`
* `platform`
* `instrument_model`
* `run_center`
* `run_date`

The above columns follow the standards set by [Qiita](https://qiita.ucsd.edu/static/doc/html/gettingstartedguide/index.html). For additional help formatting your metadata see [Metadata in QIIME 2](https://docs.qiime2.org/2020.8/tutorials/metadata/), the [EMP Metadata Guide](http://www.earthmicrobiome.org/protocols-and-standards/metadata-guide/), [QIIMP](https://qiita.ucsd.edu/iframe/?iframe=qiimp), and NMDC's [Introduction to Metadata and Ontologies](https://microbiomedata.org/introduction-to-metadata-and-ontologies/).

**Symlinks to metadata and FASTQ manifest files**

It's a good idea to keep current versions of your metadata file (and perhaps your FASTQ manifest files) in a dedicated metadata directory in your project directory. Then make a symbolic link to these files in the `00-data` directory.  Use the code below to remove the test files and create links to your own metadata and FASTQ manifest files (the files in `/path/to/metadata` can be named however you like):

```
cd /path/to/tourmaline/00-data
rm metadata.tsv manifest_se.csv manifest_pe.csv
ln -s /path/to/metadata/metadata.tsv metadata.tsv
ln -s /path/to/metadata/manifest_se.csv manifest_se.csv
ln -s /path/to/metadata/manifest_pe.csv manifest_pe.csv
```

**Helper script**

Remember, as we saw above in the section **Initialize from an existing Tourmaline directory**, if you've done all the steps above once, you can use the script `initialize_dir_from_existing_tourmaline_dir.sh` to copy all those files to a new directory for future instances of Tourmaline.

