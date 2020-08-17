### Clone the Tourmaline repository

Navigate to your project directory and clone the Tourmaline repository there. In the example below and following steps, replace "/PATH/TO/PROJECT" with the full path to your project directory (e.g., "$HOME/workshop"):

```
cd $HOME/workshop
git clone https://github.com/aomlomics/tourmaline.git
```

It's a good idea to rename the `tourmaline` directory to something else before running the test data[^1].

[^1]: In fact, it's always a good idea to rename the `tourmaline` directory after cloning it, because we'll want to clone a fresh copy of this directory whenever we want to preserve the previous output of a run, or run with different sample sets, parameters, or databases. To initialize a new `tourmaline` directory with the files and symlinks of an existing one, from the new `tourmaline` directory (renamed) run `scripts/scripts/copy_symlinks_from_existing_tourmaline_dir.sh /path/to/existing/tourmaline`.

For example:

```
mv tourmaline tourmaline-test
```

Now change directories to `tourmaline-test`:

```
cd tourmaline-test
```



### Snakefile: Mac or Linux

Tourmaline comes with support for both Mac and Linux operating systems. Due to some difference in the way similar commands work on the two systems (e.g., md5/md5sum, gzcat/zcat), two different Snakefiles are provided. Activate the Snakefile for your system by setting a symbolic link:

```
# if you have a mac system
ln -s Snakefile_mac Snakefile
# if you have a linux system
ln -s Snakefile_linux Snakefile
```

You can see where your symbolic links point with the command `ls -l`. When you run Snakemake/Tourmaline, it will use whichever file `Snakefile` points to.

### Download the reference database

The test dataset is a 16S dataset sequenced using the 515F-806R primers. Download the following files from https://docs.qiime2.org/2020.6/data-resources/#silva-16s-18s-rrna:

* Silva 138 SSURef NR99 515F/806R region sequences

* Silva 138 SSURef NR99 515F/806R region taxonomy

### Edit and 

The Tourmaline repository comes ready to go with test 18S rRNA fastq sequence data and a corresponding reference database. 

#### Edit the fastq manifest files

To run the test data, you must edit the manifest files `00-data/manifest_se.csv` and `00-data/manifest_pe.csv` to point to the absolute filepaths of the sequences in your local copy of `tourmaline` (which you renamed to `tourmaline-test`). For example, if the filepath of your project is `$HOME/workshop`, these commands will fix the manifest files (change `$HOME` to the absolute path of your home directory):

```
cd /Users/myusername/workshop-2019.11/tourmaline-test/00-data
cat manifest_pe.csv | sed 's|/PATH/TO/PROJECT/tourmaline|/Users/myusername/workshop-2019.11/tourmaline-test|' > temp
mv temp manifest_pe.csv 
cat manifest_se.csv | sed 's|/PATH/TO/PROJECT/tourmaline|/Users/myusername/workshop-2019.11/tourmaline-test|' > temp
mv temp manifest_se.csv
```

#### Edit the config File

The configuration file is `config.yaml`. It must be edited to contain the paths to your data and the parameters you want to use. `Snakefile` and `config.yaml` should describe all the inputs, parameters, and commands needed to produce the desired output.

The configuration file `config.yaml` comes ready to run with the test data. However, please note that, because the sequencing depth of the test dataset is very low and the sequences are short (120 bp), *several of the parameters in the config file are not appropriate for a normal run of Tourmaline/QIIME 2.* Specifically, the following parameter settings in `config.yaml` should be changed when you run your own data:

```
deblur_trim_length: 100  # increase to minimum acceptable ASV length
dada2se_trunc_len: 0     # change to point where quality drops below ~Q30
dada2pe_trunc_len_f: 0   # change to point where quality drops below ~Q30
dada2pe_trunc_len_r: 0   # change to point where quality drops below ~Q30
core_sampling_depth: 50  # increase to desired rarefaction depth
alpha_max_depth: 50      # increase to desired rarefaction depth
```

A second config file called `config_miseq.yaml` is included with parameters that might be appropriate for a 2x300bp MiSeq run. *Always tailor your parameters to your data empirically, using tools like [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) and [Figaro](https://github.com/Zymo-Research/figaro).* By default, Snakemake will use the parameters in the file called `config.yaml`, so make sure that file has the parameters you want to use.

---

This section describes how to prepare your data and then run the workflow.

### Prepare data

Tourmaline steps covered in this section (logic described below):

* Step 0: Assess and format data

Note: Currently, Tourmaline does not do demultiplexing and quality filtering (support for this may be added later). You should demultiplex and quality filter your fastq data yourself, then gzip the resulting per-sample fastq files.

#### Format metadata

Your metadata, also known as a mapping file, should be a tab-delimited text file (e.g., exported from Excel) with samples as rows and metadata categories as columns. 

Sample metadata should include basic sample information like `collection_timestamp`, `latitude`, and `longitude`, plus categories that describe treatment groups and environmental metadata relevant to your samples. It's important to have rich and complete sample metadata before you begin your analyses.

Processing information is also part of your metadata and includes information about how the samples were sequenced.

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

The above columns follow the standards set by [Qiita](https://qiita.ucsd.edu/static/doc/html/gettingstartedguide/index.html). For additional help see [Metadata in QIIME 2](https://docs.qiime2.org/2020.6/tutorials/metadata/), the [EMP Metadata Guide](http://www.earthmicrobiome.org/protocols-and-standards/metadata-guide/), [QIIMP](https://qiita.ucsd.edu/iframe/?iframe=qiimp), and NMDC's [Introduction to Metadata and Ontologies](https://microbiomedata.org/introduction-to-metadata-and-ontologies/) for help formatting your metadata.

#### Format sequence data

Tourmaline supports amplicon sequence data that is already demultiplexed (fastq manifest format). Using the sample names in your metadata file and the absolute filepaths to the forward and reverse demultiplexed sequence files (`.fastq.gz`) for each sample, create a fastq manifest file. See [Fastq Manifest Formats](https://docs.qiime2.org/2020.6/tutorials/importing/#fastq-manifest-formats) (QIIME 2) for instructions for creating this file. If your sequences are not already demultiplexed (e.g., they need to be imported as type `EMPPairedEndSequences`), you can use the commands `qiime tools import` and `qiime demux emp-paired` to demuliplex them, then unzip the archives and merge the manifest files, taking care to change the second column to `absolute-filepath` and ensure the sample IDs match those in your metadata file (the included script `create_manifest_from_metadata.py` can help with this).

Note: While `qiime tools import` supports both `.fastq` and `.fastq.gz` formats, using `.fastq.gz` format is strongly recommended because it is $HOME5x faster and minimizes disk usage. (Hint: Gzipped files can still be viewed using `zcat` with `less` or `head`.)

#### Set up data directory

We'll use variables to reference our project and databases directories:

```
PRJ=/PATH/TO/PROJECT
DB=/PATH/TO/DATABASES
```

Clone a new copy of the Tourmaline repository inside your working directory:

```
cd $PRJ
git clone https://github.com/aomlomics/tourmaline.git
cd tourmaline
```

#### Copy metadata and manifest files or create symbolic links to them

Copy your metadata file and fastq manifest file(s) to `$PRJ/tourmaline/00-data` or create symbolic links to them. Use the code below to remove the test files and create links to your own metadata and fastq manifest files (the files in $PRJ/metadata can be named however you like):

```
cd $PRJ/tourmaline/00-data
rm metadata.tsv manifest_se.csv manifest_pe.csv
ln -s $PRJ/metadata/metadata.tsv metadata.tsv
ln -s $PRJ/metadata/manifest_se.csv manifest_se.csv
ln -s $PRJ/metadata/manifest_pe.csv manifest_pe.csv
```

#### Create symbolic links to reference sequence and taxonomy data

Reference sequences and taxonomy are used by QIIME 2 to assign taxonomy to the representative sequences you get from Deblur and DADA2. The sequence (full-length and trimmed to primers) and taxonomy files, and their QIIME 2 archive derivatives, can be used for multiple studies and need only exist in one place on your computer. Therefore, it may be best to store these files in a special directory for databases, then create symbolic links in the respective project subdirectories.

Symbolic links to the QIIME 2-formatted reference sequence fasta and taxonomy files can go here (example locations of files shown):

```
cd $PRJ/tourmaline/00-data
rm refseqs.fna reftax.tsv
ln -s $DB/16s/16s_refseqs.fna refseqs.fna
ln -s $DB/16s/16s_reftax.tsv reftax.tsv
```

The first time you run Tourmaline with a given amplicon locus, the files below will be created. However, for future projects with that same amplicon locus, you can put these files in your databases directory. You will have to make the directory `01-imported` before creating the symbolic links:

```
mkdir $PRJ/tourmaline/01-imported
cd $PRJ/tourmaline/01-imported
ln -s $DB/16s/16s_refseqs.qza refseqs.qza
ln -s $DB/16s/16s_reftax.qza reftax.qza
ln -s $DB/16s/16s_refseqs_515f_806r.qza refseqs_extracted.qza
ln -s $DB/16s/16s_classifier.qza classifier.qza
```

For Snakemake to work with these symbolic links, you may have to run `snakemake --cleanup-metadata <filenames>` on them first.


