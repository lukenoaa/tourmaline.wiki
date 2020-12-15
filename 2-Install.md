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
* copy your whole Tourmaline directory out of the container when the run is completed.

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

Remove all stopped containers, all networks not used by at least one container, all images without at least one container associated to them, and all build cache:

```
docker system prune -a
```

