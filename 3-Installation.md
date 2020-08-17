## Dependencies

Tourmaline requires the following software:

* Conda
* QIIME 2 version 2020.6
* Snakemake
* BioPython
* Pandoc
* Tabulate
* Tabview

## Installation steps

### Conda

First, if you don't have Conda installed on your machine, install [Miniconda](https://conda.io/miniconda.html) for your operating system (Python 3.7+ version).

### QIIME 2

Second, install QIIME 2 in a Conda environment, if you haven't already. See the instructions at [qiime2.org](https://docs.qiime2.org/2020.6/install/native/). For example, on macOS these commands will install QIIME 2 inside a Conda environment called `qiime2-2020.6` (for Linux, change "osx" to "linux"):

```
wget https://data.qiime2.org/distro/core/qiime2-2020.6-py36-osx-conda.yml
conda env create -n qiime2-2020.6 --file qiime2-2020.6-py36-osx-conda.yml
```

### Snakemake and other dependencies

Third, activate your QIIME 2 environment and install Snakemake, BioPython, Pandoc, Tabulate, and Tabview:

```
conda activate qiime2-2020.6
conda install -c bioconda snakemake biopython pandoc tabulate tabview
```

Note: Tabview is not technically a dependency of Tourmaline, but it's incredibly useful for viewing tab- or comma-delimited files in your Terminal. It works like `less`; just type `tabview FILE` instead of `less FILE`. Once you've used it, you'll want to install it in every Conda environment you make!

### Tourmaline

Finally, you will install Tourmaline. "Installation" here is just copying the files to your computer. You will do this in the next step by "cloning" a copy of the GitHub repository.

