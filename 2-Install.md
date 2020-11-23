## Dependencies

Tourmaline requires the following software:

* Conda
* QIIME 2 version 2020.8
* QIIME 2 plugin: empress
* Snakemake
* Python packages: biopython, tabulate
* R packages: msa, odseq
* Command-line tools: pandoc, tabview

## Installation options

### Option 1: Native installation

The native installation builds on the Conda installation of QIIME 2.

#### Conda

First, if you don't have Conda installed on your machine, install [Miniconda](https://conda.io/miniconda.html) for your operating system (Python 3.7+ version).

#### QIIME 2

Second, install QIIME 2 in a Conda environment, if you haven't already. See the instructions at [qiime2.org](https://docs.qiime2.org/2020.8/install/native/). For example, on macOS these commands will install QIIME 2 inside a Conda environment called `qiime2-2020.8` (for Linux, change "osx" to "linux"):

```
wget https://data.qiime2.org/distro/core/qiime2-2020.8-py36-osx-conda.yml
conda env create -n qiime2-2020.8 --file qiime2-2020.8-py36-osx-conda.yml
```

#### Snakemake and other dependencies

Third, activate your QIIME 2 environment and install Snakemake and other dependencies:

```
conda activate qiime2-2020.8
conda install -c bioconda snakemake biopython tabulate pandoc tabview
conda install -c bioconda bioconductor-msa bioconductor-odseq
pip install git+https://github.com/biocore/empress.git
qiime dev refresh-cache
```

Note: Tabview is not technically a dependency of Tourmaline, but it's incredibly useful for viewing tab- or comma-delimited files in your Terminal. It works like `less`; just type `tabview FILE` instead of `less FILE`. Once you've used it, you'll want to install it in every Conda environment you make!

#### Tourmaline

Finally, you will install Tourmaline. "Installation" here is just copying the files to your computer. You will do this in the next step by "cloning" a copy of the GitHub repository.

### Option 2: Docker container

An alternative to the native installation is a Docker container. Here are the steps to follow:

#### Docker Desktop

Make sure Docker is installed on your system. If you are using a laptop or desktop machine, you can [install](https://docs.docker.com/get-docker/) Docker Desktop (Mac or Windows) or Docker (Linux). If you are on a compute cluster, you may need to contact your system administrator. This command will list your Docker images and make sure the Docker daemon is running:

```
docker images
```

Make sure Docker has enough memory. On Docker for Mac, the default memory is 2 GB. Go to Preferences -> Resources -> Advanced -> Memory and increase the maximum memory to 8 GB or more if possible.

#### Docker image

Download the Docker image from DockerHub:

```
docker pull aomlomics/tourmaline
```

List your Docker images again to make sure the `tourmaline` image is there:

```
docker images
```

#### Docker container

Now create and run a container:

```
docker run -v $HOME:/data/myhome -it aomlomics/tourmaline
```

#### External files

The `-v` (volume) flag above allows you to mount a local file system volume (in this case your home directory) to read/write from your container. For large files, you can mount a second volume, such as an external hard drive, by adding a second `-v` parameter, e.g., `-v /Volumes/mydrive:/data/mydrive `. 

Use mounted volumes to:

* copy metadata and manifest files to your container,
* create symbolic links from your container to your FASTQ files and reference database, and
* copy your whole tourmaline directory out of the container when the run is completed.

To access files that aren't on a mounted volume, from outside the container (running or not), use these commands:

```
docker cp container:source_path destination_path # container to file system
docker cp source_path container:destination_path # file system to container
```

#### Common errors

If you get an error "Plugin error from feature-classifier: Command ... died with <Signals.SIGKILL: 9>.", this means your Docker container ran out of memory. Go to Preferences -> Resources -> Advanced -> Memory and increase the maximum memory to 8 GB or more if possible.

#### Restart a container

You can stop a container by typing `exit`. The container will still be running.

See all your containers with this command:

```
docker ps -a
```

Start a container using its container ID or name with this command:

```
docker start -ia CONTAINER
```

#### Remove containers and images

Remove a Docker container:

```
docker container rm CONTAINER
```

Remove a Docker image:

```
docker rmi IMAGE
```

Remove:

- all stopped containers
- all networks not used by at least one container
- all images without at least one container associated to them
- all build cache 

```
docker system prune -a
```

## Helper scripts

Tourmaline comes with the following helper scripts in the `scripts` directory. Some of these might come in handy in setting up your workflow:

*initialize_dir_from_existing_tourmaline_dir.sh* – From the main directory of a newly cloned tourmaline directory, run this script to copy the config.yaml and Snakefile from an existing tourmaline directory, remove the test files, then copy the data files and symlinks from the existing tourmaline directory. Very useful when re-running an analysis on the same dataset. Simply clone a new copy of Tourmaline, then run this script to copy everything from the old Tourmaline directory to the new one, then make your desired changes to the parameters.

```
scripts/initialize_dir_from_existing_tourmaline_dir.sh /path/to/existing/tourmaline
```

*create_manifest_from_fastq_directory.py* – Create a FASTQ manifest file from a directory of FASTQ files. This script makes the following assumptions: the first characters after the sample names are "\_S[0-9]{1,3}"; only Lane 1 data is present ("\_L001"); R1 and R2 files are both present; and only one file (with suffix "\_001") is present for each of R1 and R2.

```
scripts/create_manifest_from_fastq_directory.py /path/to/fastq/dir \
00-data/manifest_pe.csv 00-data/manifest_se.csv
```

*match_manifest_to_metadata.py* – Given a metadata file and a FASTQ manifest file, generate two new manifest files (paired-end and single-end) corresponding to the samples in the metadata file. This can be useful if you demultiplexed from "Earth Microbiome Project (EMP) protocol" format for paired-end reads and unzipped the output to get the manifest file.

```
scripts/match_manifest_to_metadata.py 00-data/metadata.tsv /path/to/demux/data/MANIFEST \
00-data/manifest_pe.csv 00-data/manifest_se.csv
```

*fastqc_per_base_sequence_quality_dropoff.py* – Determine the position where median per base sequence quality drops below some fraction (default: 0.90) of its maximum value. This is useful for defining 3' truncation positions in DADA2 (trunc-len) and Deblur (trim-length). This script should be run separately for Read 1 and Read 2 fastqc/multiqc output.

```
scripts/fastqc_per_base_sequence_quality_dropoff.py \
--input /path/to/fastqc-R1/multiqc_data/mqc_fastqc_per_base_sequence_quality_plot_1.txt \
--cutoff 0.85
```

*detect_amplicon_locus.py* – Try to guess the amplicon locus of a fasta file based on the first four nucleotides. Used by rule `repseq_detect_amplicon_locus`.

```
scripts/detect_amplicon_locus.py \
-i 02-output-dada2-pe/00-table-repseqs/repseqs.fasta \
> 02-output-dada2-pe/00-table-repseqs/repseqs_amplicon_type.txt
```

*fastaLengths.pl* – Calculate the length of every sequence in a fasta file. Used by rule `repseq_length_distribution`.

```
scripts/fastaLengths.pl 02-output-dada2-pe/00-table-repseqs/repseqs.fasta \
> 02-output-dada2-pe/00-table-repseqs/repseqs_lengths.txt
```

*run_odseq.R* – Determine which representative sequences are likely to be outliers using the R package *odseq*. Used by rule `alignment_detect_outliers`.

```
Rscript --vanilla scripts/run_odseq.R 02-output-dada2-pe/01-alignment-tree-taxonomy/aligned_dna_sequences.fasta affine 1000 0.025 02-output-dada2-pe/01-alignment-tree-taxonomy/aligned_dna_sequences_outliers.csv
```

*snakefile_mac_to_linux.sh* – From the main directory, run this script after making changes to `Snakefile_mac` to change Mac-specific commands to Linux-specific commands in `Snakefile_linux`. Warning: Editing the Snakefile could have unintended consequences (advanced).

```
scripts/snakefile_mac_to_linux.sh
```

