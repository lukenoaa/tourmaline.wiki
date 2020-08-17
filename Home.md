### Tourmaline Wiki

Tourmaline is an amplicon sequence processing workflow for Illumina sequence data that uses [QIIME 2](https://qiime2.org) and the software packages it wraps. Tourmaline manages commands, inputs, and outputs using the [Snakemake](https://snakemake.readthedocs.io/en/stable/) workflow management system.

Why should you use Tourmaline?

* **QIIME 2.** The core commands of Tourmaline are all commands of QIIME 2, one of the most popular amplicon sequence analysis software tools availalbe. You can easily print all of the QIIME 2 and other shell commands of your workflow before or while running the workflow.
* **Directory structure.** Every Tourmaline run produces the exact same directory structure, so you always know where your outputs are, and you can analyze multiple outputs in parallel programmatically.
* **Configuration file.** Parameters are set in a single configuration file, so it's easy to see what your workflow is doing and make changes for a subsequent run.
* **Parameter optimization.** The configuaration file and standard directory structure make it easy to test and compare different parameter sets to optimize your workflow.
* **Reports.** Every Tourmaline run produces an HTML report, making it easy to see a summary of your metadata and outputs, with links to web-viewable QIIME 2 visualization files.

Ready to get started? The Wiki describes in detail how to use Tourmaline; see the sidebar on the right. If you want to get started right away, following the Quick Start instructions below.

### Quick Start

