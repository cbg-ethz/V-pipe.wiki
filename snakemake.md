# Snakemake

V-Pipe uses Snakemake (see [documentation](https://snakemake.readthedocs.io/en/stable/)), a robust workflow management system written in Python. The workflow is decomposed into so-called rules. Rules define how to obtain output files from input files. Users can easily adjust the parameters used by the different rules through the configuration file ``vpipe.config``. For more experienced users, V-pipe serves as a modular and extensible backbone, meaning that users can easily customized the workflow by adding or excluding rules according to their specific requirements.  

## Basic example

As an example, we create a rule for reconstruction of viral haplotypes using QuasiRecomb (Töpfer et al, 2013). 
A rule is defined by a name (here, ``haplotype``) and a number or directives (here, ``input``, ``output`` and ``shell``). 
 
```python
rule haplotype:
     input:
         "/path/to/aligned_reads.bam"
     output:
         "/path/to/output/quasispecies.fasta"
     shell:
         "QuasiRecomb -i {input} -o /path/to/output/"
```
Rules can be generalized using wildcards. 

## V-pipe rule graph

[[images/workflow_1_alignv2.png]]
![](https://github.com/cbg-ethz/V-pipe.wiki.git/blob/master/images/workflow_1_alignv2.png)
