# Getting started

Snakemake (>= 3.9.0) is now integrated with the conda package manager, which allows to define the vpipe workflow together with its software dependencies. In order to use this feature, we strongly advise to install snakemake using conda. Additionally, we advise to install Python 3.5 or later versions, as required Snakemake versions depend on it. 

## Install conda

Conda is a package management system, as well as an environment environment manager application. Particularly, conda allows you to install the workflow dependencies into an isolated environment. Before continuing with snakemake installation, let's check if conda is installed and if it is in your PATH. Type in a terminal `conda -V`, if conda is installed you should see somehting like the following:

```
conda 4.2.13
```

If you need to install conda, please refer to the [documentation](https://conda.io/docs/install/quick.html). 

[//]: # (To create a conda environment, use the conda create command, followed by the name <here, vpipe> you wish to call it:)


## Install snakemake

```
conda install -c bioconda snakemake
```

## V-pipe


```
git clone https://github.com/cbg-ethz/V-pipe.git
```

### Input files

As input, V-pipe takes the raw sequencing data in fastq format and the reference sequence in fasta format. Particularly, paired-end sequencing is supported, in which case two fastq-files are expected as input. Additionally, a configuration file containing user-configurable options can be provided (see [options](https://github.com/cbg-ethz/V-pipe/wiki/options)). Below, we show how the working direcoty is expected lo look,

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

Reference sequences are well established for many virus populations. However, due to the high diversity, virus populations oftentimes diverge from those reference sequences considerably. Therefore, we map reads against an initial (cohort) consensus. In addition to a reference sequence, user can provide the initial consensus from an independent cohort or study. The fasta file is expected to be stored in the `reference` directory, e.g., 

```
references
├──HXB2.fasta
└──initial_consensus.fasta

```

If the consensus is not provided, it is built from the samples using *de novo* aligner vicuna (for more information about the aligner, see the [project](https://www.broadinstitute.org/viral-genomics/vicuna) website).

## Running V-pipe

First, open a terminal and change into the **working directory** where input files are stored. If it is the first time you attempt to run V-pipe, we advise to check whether output files can be created from the inputs, using the `--dryrun` option. 
```
snakemake --dryrun -s /path/to/V-pipe/vpipe.snake
```
The `--dryrun`  option allows you to see the scheduling plan including interpretation of wildcards. 


In order to execute the steps, type:
```
snakemake -s /path/to/V-pipe/vpipe.snake --use-conda
```


