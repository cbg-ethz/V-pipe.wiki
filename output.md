## Output files

For each sample, V-pipe provides several output files that are located in the corresponding sample-specific directory. First, the alignment file and consensus sequences are located in the `alignments` and `references` subdirectories, respectively. Second, output files containing SNVs and viral haplotypes are located in the `variants` subdirectories.

Below, we provide an example of relevant output files and their locations, following the same structure as in the [getting_started](https://github.com/cbg-ethz/V-pipe/wiki/getting_started)) section,
```
working_directory
├─references
│   └───HXB2.fasta
└─samples
  ├── patient1
  │   ├── 20100113
  │   │   ├──alignments
  │   │   |  └──REF_aln.bam
  │   │   ├──references
  |   |   |  ├──ref_ambig.fasta
  |   |   |  └──ref_majority.fasta
  |   |   └──variants
  |   |      └──SNVs
  |   |         └──snvs.csv
  │   └── 20110202
  │      ├──alignments
  │       |  └──REF_aln.bam
  │       ├──references
  |       |  ├──ref_ambig.fasta
  |       |  └──ref_majority.fasta
  |       └──variants
  |          └──SNVs
  |             └──snvs.csv
  └── patient2
          ├──alignments
          |  └──REF_aln.bam
          ├──references
          |  ├──ref_ambig.fasta
          |  └──ref_majority.fasta
          └──variants
             └──SNVs
                └──snvs.csv
```
