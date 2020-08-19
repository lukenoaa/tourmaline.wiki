## Tourmaline Wiki

This Wiki describes in detail how to use Tourmaline. Navigate using the sidebar on the right. 

Tourmaline is an amplicon sequence processing workflow for Illumina sequence data that uses [QIIME 2](https://qiime2.org) and the software packages it wraps. Tourmaline manages commands, inputs, and outputs using the [Snakemake](https://snakemake.readthedocs.io/en/stable/) workflow management system.

### Why should I use Tourmaline?

#### QIIME 2

The core commands of Tourmaline are all commands of QIIME 2, one of the most popular amplicon sequence analysis software tools available. You can easily print all of the QIIME 2 and other shell commands of your workflow before or while running the workflow.

#### Configuration file

Parameters are set in a single configuration file, so it's easy to see what your workflow is doing and make changes for a subsequent run.

#### Directory structure

Every Tourmaline run produces the exact same directory structure, so you always know where your outputs are, and you can analyze multiple outputs in parallel programmatically.

#### Parameter optimization

The configuaration file and standard directory structure make it easy to test and compare different parameter sets to optimize your workflow.

#### Reports

Every Tourmaline run produces an HTML report, making it easy to see a summary of your metadata and outputs, with links to web-viewable QIIME 2 visualization files.

#### Downstream analysis tools

The structured output of Tourmaline makes it easy to feed the workflow into the R or Python tools of your choice, such as the Tourmaline Toolkit notebooks included in this repository.

### Cowabunga! I'm convinced. Where do I start?

If this is your first time using Tourmaline or Snakemake, you may want to browse the Wiki pages on the right. If you want to get started right away, check out the Quick Start below.

## Quick Start

To initialize a new `tourmaline` directory with the files and symlinks of an existing one, from the new `tourmaline` directory (renamed) run:

```
scripts/initialize_dir_from_existing_tourmaline_dir.sh /PATH/TO/EXISTING/TOURMALINE
```

