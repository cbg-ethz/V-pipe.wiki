# Getting started

V-Pipe uses Snakemake, a robust workflow management system written in Python. Snakemake (>= 3.9.0) is now integrated with the conda package manager, which allows to define the vpipe workflow together with its software dependencies. In order to use this feature, we strongly advise to install Snakemake using Conda. Additionally, we advise to install Python 3.5 or later versions, as required Snakemake versions depend on it. 

## Installation for UNIX-like operating systems
V-pipe integrates various open-source software packages. In order to avoid installation burdens, as well as overcome incompatibilities due to different software versions, we provide Conda environments for each module.

### Install conda

Conda is a cross-platform package management system, as well as an environment manager application. Particularly, conda allows you to install the workflow dependencies into an isolated environment. Before proceeding with Snakemake installation, check if conda is installed and if it is in your PATH. Type in a terminal `conda -V`, if conda is installed you should see something like the following:

```
conda 4.2.13
```

If you need to install conda, please refer to the [documentation](https://docs.conda.io/projects/continuumio-conda/en/latest/user-guide/install/index.html). We recommend to install miniconda3, and make sure that the `.bash_profile` file includes the path to miniconda3, taking precedence over previous Conda (or Anaconda) installations. 

[//]: # (To create a conda environment, use the conda create command, followed by the name <here, vpipe> you wish to call it:)

#### Install Python 
Now, let’s proceed with the installation of Python (≥ 3.5). If Python is installed (and if it is in your PATH), you should be able to read the version number, after typing in a terminal: `python −−version`. Also, the Python version should correspond to the conda distrbution you have installed. If Python is not installed or the version is outdated (< 3.5), please install a newer Python version as follows:

```
conda install python=3.6
```

### Install Snakemake

For installing Snakemake, type the following:

```
conda install -c bioconda snakemake
```

If Snakemake was succesfully installed, we can have a look at the command line help with `snakemake −−help` . Note that, e.g. , if you wish to use the Conda integration, the command-line option `–use-conda` must be added to the execution command.


Here, we have used the bioconda channel. A Conda channel refers to a repository where Conda looks for packages. Many bioinformatics tools are available through the bioconda channel and, particularly, most V-pipe’s software dependencies are included in this repository. Although Conda is a cross-platform tool, bioconda pre-compiled packages are not tested in Windows. For this reason, this installation mode is only recommended for Linux and Mac OS.


### V-pipe

Finally, the pipeline (script, configuration file, conda environments and test data) can be retrieved from github. In a terminal, change to the directory into which you wish to clone the repository and type:

```
git clone https://github.com/cbg-ethz/V-pipe.git
```

## Input files

V-pipe is designed with hierarchically organized data in mind, and it expects the input files to be grouped by samples. In this context, samples can refer to, e.g. , patient samples or biological replicates of an experiment. In order to distinguish, different datasets belonging to the same sample, a second level is expected, and it can refer to, e.g. , sample dates. Below, we show how the working directory is expected lo look,

```
working_directory
├─references
│   └───HXB2.fasta
└─samples
  ├── patient1
  │   ├── 20100113
  │   │   └──raw_data
  │   │      ├──patient1_20100113_R1.fastq
  │   │      └──patient1_20100113_R2.fastq
  │   └── 20110202
  │       └──raw_data
  │          ├──patient1_20100202_R1.fastq
  │          └──patient1_20100202_R2.fastq
  └── patient2
      └── 20081130
          └──raw_data
             ├──patient2_20081130_R1.fastq
             └──patient2_20081130_R2.fastq

```


As input, V-pipe requires the raw sequencing data in fastq format (compressed or uncompressed), and a reference sequence in fasta format. Particularly, paired-end sequencing is supported, in which case two fastq-files are expected as input. Additionally, a configuration file containing user-configurable options should be provided (see [options](https://github.com/cbg-ethz/V-pipe/wiki/options)).
**NOTES**:
1. Patient identifiers and sample dates, or alternatives choosen for the two-level directory hierarchy, must not contain underscores. Similarly, the reference's FASTA file must not contain underscores.
2. Input files named as `R1.fastq` or `R1.fastq.gz` are not handled. A prefix before specifying whether the file corresponds to the forward or reverse set of reads is expected. In the example above, we prepend the patient identifier and the sample date, however, any other string will do. 

Reference sequences are well established for many virus populations. However, due to the high diversity, virus populations oftentimes diverge from those reference sequences considerably. In order to reduce biases introduced by reference-based read mapping, we use ngshmmaling (see [repository](https://github.com/cbg-ethz/ngshmmalign)) aligner. This aligner uses an initial reference (named cohort_consensus.fasta) to obtain an initial rough alignment, which, in turn, is used for building a profile Hidden Markov Model (profile-HMM). Thereby, features shared among related sequences are captured through position-specific scores. The fasta file is expected to be stored in the `reference` directory, e.g., 

```
references
├──HXB2.fasta
└──cohort_consensus.fasta

```

This initial consensus can be obtained from an independent cohort or study, from available reference sequences or can be built *de novo*. If the cohort_consensus.fasta file is not provided, an initial consensus is generated assembling reads *de novo* using software Vicuna (for more information, see [project](https://www.broadinstitute.org/viral-genomics/vicuna) website).

Now, the reference sequence (here, HXB2.fasta) is used for pre-filtering reads before running Vicuna, as well as for the alignment “lift-over”. Sequencing reads from each sample are aligned against the profile-HMM. The “lift-over” allow the final alignments to be reported with respect to a reference sequence complying to numbering positions conventionally used for downstream analyses. For instance, for HIV-1 the standard reference sequence is HXB2.

**NOTE**: If SNV calling is to be carried out by ShoRAH, the header in the reference's FASTA file must not contain periods.

## Running V-pipe

First, open a terminal and change into the **working directory** where input files are stored. If it is the first time you attempt to run V-pipe, we advise to check whether output files can be created from the inputs, using the `--dryrun` option. 
```
snakemake --dryrun -s /path/to/V-pipe/vpipe.snake
```
The option `--dryrun`  allows you to see the scheduling plan including interpretation of wildcards. 


In order to execute the pipeline in a single node, type:
```
snakemake -s /path/to/V-pipe/vpipe.snake --use-conda -p 2>&1
```

Additionally, you can specify the maximum number of cores that can be used for the rules taht support parallel execution, e.g.:
```
snakemake -s /path/to/V-pipe/vpipe.snake --use-conda -p --cores 2 2>&1
```

Optionally, you can redirect the standard ouput and standard error to file `log.txt`, e.g.;
```
snakemake -s /path/to/V-pipe/vpipe.snake --use-conda -p 2>&1 | tee log.txt
```

### Running V-pipe on a LSF cluster

For most applications, running V-pipe on a local machine may not be efficient. When running V-pipe on a cluster, every rule is executed as an independent job, but each job is scheduled only after its input files become available. To schedule jobs on a LSF cluster, you can run V-pipe using option `--cluster`, e.g

``
snakemake -s /path/to/V-pipe/vpipe.snake --cluster "bsub -M {params.mem} -n {threads} -W {params.time} -R \"rusage [mem={params.mem},scratch={params.scratch}]\" -e {log.errfile} -o {log.outfile}" -j 100 --use-conda -p
``

Using this command, at most 100 jobs will be launched (option `-j`) and resources (e.g memory, time and threads) will be requested as indicated under the directive params for each rule. In addition, by using option `--use-conda`, Conda environments specific for each rule will be created and all dependencies will be fetched from the specified channel.

