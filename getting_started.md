# Getting started

Snakemake (>= 3.9.0) is now integrated with the conda package manager, which allows to define the vpipe workflow together with its software dependencies. In order to use this feature, we strongly advise to install snakemake using conda. Additionally, we advise to install Python 3.5 or later versions, as required Snakemake versions depend on it. 

### Install conda

Conda is a package management system, as well as an environment environment manager application. Particularly, conda allows you to install the workflow dependencies into an isolated environment. Before continuing with snakemake installation, let's check if conda is installed and if it is in your PATH. Type in a terminal `conda -V`, if conda is installed you should see somehting like the following:

```
conda 4.2.13
```

If you need to install conda, please refer to the [documentation](https://conda.io/docs/install/quick.html). 

[//]: # (To create a conda environment, use the conda create command, followed by the name <here, vpipe> you wish to call it:)


### Install snakemake

```
conda install -c bioconda snakemake
```

```
git clone https://github.com/cbg-ethz/V-pipe.git
```
