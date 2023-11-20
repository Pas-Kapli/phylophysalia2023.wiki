# Pre-processing

Prepare the folders that we will be using throughout the tutorial

```bash
mkdir birds-exerc
cd birds-exerc
mkdir data alignments scripts concatenation phylo
cd data 
wget XXXX
cd ../scripts
wget XXXX
cd ../alignments
```

# Dataset

# Alignment

## Background
Identifying homologous residues across genes entails aligning the genes, through the addition of gaps within the sequences so that, in the final multiple sequence alignment, the residues in each column of the alignment should have descended from the same ancestral residue.

The most commonly used methods adopt the progressive approach, including Muscle, Clustal and MAFFT. These methods first make a rough estimate of how similar each pair of sequences is and use this information to produce an approximate guide tree of relationships between sequences. They then build up the alignment by first aligning the most similar pair of sequences and progressively adding more distantly related sequences, according to the guide tree, to this fixed alignment. The major drawback of this approach is that the alignment errors early on propagate throughout the alignment of all sequences. To address this problem most of these aligners include refinement steps, in which they improve the guide tree and subsequently the alignment.

In this tutorial we will use [mafft](https://mafft.cbrc.jp/alignment/software/) that has been shown across several independent studies to perform consistently better (EXAMPLE PAPERS)

## Alignment with mafft

make sure you are in the "alignments" subfolder. 

for a single alignment, the command is:

```bash
mafft --auto XXXX.fasta > XXX.mafft
```
We have in total 100 alignments. To save some time we will only align the first 10 fasta file and download the rest
for multiple alignments, we run the alignments with a bash for-loop:

```bash
for i in `ls ../data/*fasta | head -n 10`; do mafft --auto $i > $i.mafft
mv ../data/*mafft .
wget XXX
```

Use [`alan`](https://github.com/mpdunne/alan) to display one of the alignments in the terminal:

```bash
alan cds10010_intron1.fasta.mafft
```


# Alignment Filtering

In phylogenetics, we are interested in accurately reconstructing orthologous sequences and often aim to avoid misaligned areas that might assume false site homology that might affect phylogenetic inference. A common strategy is to filter ambiguously aligned regions. Filtering can be based on ad hoc criteria regarding alignment quality such as gappyness and sequence similarity or by retaining only the alignment positions that are robust to changes in alignment parameters. Reports on the impact of alignment trimming on the quality of downstream phylogenetic analysis vary, and hence trimming should be used cautiously.

A sensible way of assessing the best level and type of filtering for your data is to quantify a

We will follow a very mild trimming approach that has proven to be the least consequential in terms of biasing the results aiming to remove sites that are represented by a small portion of the taxa involved in the alignment. This usually corresponds to the most gappy regions of the alignment and consequently, the hardest to align. We will remove extremely divergent sequences that possibly signal data errors and also sequences and loci with mostly missing data.

Convert fasta files to phylip: 

```bash
for i in *mafft; do ../scripts/fasta_to_phylip.py $i; done
```

Step 1: remove sequences with an average of >40% differences from other sequences in the alignment (with the exception of potentially distant outgroups, here galGal!)

```bash
for i in *phylip; do ../scripts/remove_alien_fasta.py $i 0.4; done
```

Step 2: remove sequences that have >50% missing data.

```bash
for i in *phylip_filt.txt; do ../scripts/filter_gappy_taxa.py $i 0.5; done
```

Step 3: remove columns with no states (all gaps).

```bash
for i in *nogappy; do ../scripts/filter_alignment_empty_columns.py $i; done
```

Step 4: remove loci that comprise >50% columns with missing data.

```bash
for i in *clean0; do ../scripts/identify_nongappy_loci.py $i 0.5; done
```

tidy up:

```bash
rm *phylip *phylip_filt.txt *phylip_filt.txt.nogappy *phylip_filt.txt.nogappy.clean0
```

mv filtered data to the folder "filtered-alignments"

```bash
mv *keep ../filtered-alignments/
```

# Concatenate filtered data

Thomas script for concatenating sequences

Check alignment size...

# Maximum likelihood analysis with RAxML-NG/IQTree

In the next steps we will perform phylogenetic inference under Maximum likelihood. There are two very popular tools for this task [RAxML-ng](https://github.com/amkozlov/raxml-ng) and [IQtree](https://github.com/iqtree). The two tools are very similar in their core functions and should provide identical results under identical parameters. We will be using RAxML as the main tool for the tutorial but the equivalent IQtree commands will also be provided throughout the exercise (except when there is no correspondence among the two tools). 

```bash
cd phylo
```

### Getting help
`--help` option displays the help menu (you can also run RAxML-NG without parameters).

### Data and Model

So we have to specify our data and model in all RAxML-NG commands.
`--msa` <FILE> option (required) specifies alignment

RAxML-NG supports alignments in FASTA and PHYLIP formats. By default, RAxML-NG will try to automatically detect alignment format based on the file contents. 

`--model` <MODEL> option (required) specifies the model of evolution in the case of analysing a single locus. Examples of possible models are GTR+G for nucleotide data, JTT+G for aa data and BIN for binary data.

If we are doing a multilocus analysis we can provide a partition file with the model assignment with the `--model` option that looks like:

```
GTR+G, locus1 = 1-580
GTR+G, locus2 = 581-2547
GTR+G, locus3 = 2548-35056
GTR+G, locus4 = 35057-47924
GTR+G, locus5 = 47925-50606
GTR+G, locus6 = 50607-67434
GTR+G, locus7 = 67435-70707
GTR+G, locus8 = 70708-72939
GTR+G, locus9 = 72940-75159
GTR+G, locus10 = 75160-76575
```

### Output
`--prefix` <NAME> option (optional) adds prefix to output files.

RAxML-NG will generate several output files. Use the `--prefix` <NAME> option to avoid over-writing them.

### Checking/optimizing your data

Use the `--check` command to check/optimize your dataset.

`--check` command checks that the MSA can actually be read and doesn’t contain sites with only undetermined characters or sequences with undetermined characters or duplicate taxon names, etc. etc. If the problems are found, a “cleaned” file is written.

```bash
raxml-ng --check --msa concatenated.fas --model partitions.txt --prefix T1
```

### Running ML search

`--search` conducts a heurstic search for the ML tree

By default, `--search` will perform 20 tree searches using 10 random and 10 parsimony-based starting trees, and pick the best-scoring topology. 
You can add the `--seed` option for reproducibility.

```bash
 raxml-ng --msa concatenated.fas --model partitions.txt --prefix T2 --threads 10 --seed $RANDOM

# IQTree for single partition inference:
# iqtree -s concatenated.fas -m GTR+G -pre T2s -T 10 -seed $RANDOM

# IQTree for single alignment inference:
# iqtree -s concatenated.fas -spp partitions.txt -pre T2c -T 10 -seed $RANDOM
```

`--tree pars{N},rand{M}` option specifies the number of starting trees

Although, the default settings is a reasonable choice for many practical cases, computational resources permitting, 
we might want to increase the number of starting trees to explore the tree space more thoroughly:

```bash
raxml-ng --msa concatenated.fas --model partitions.txt --prefix T3 --threads 10 --seed $RANDOM --tree pars{15},rand{15}

# IQTree
# iqtree -s concatenated.fas -spp partitions.txt -pre T3 -T 10 -seed $RANDOM -ntop 15
```
!5 minutes with 10 threads!

Conversely, we can perform a quick-and-dirty search from a single random starting tree using the `--search1` command:

```bash
 raxml-ng --search1 --msa concatenated.fas --model partitions.txt --prefix T4 --threads 10 --seed $RANDOM
```

See the difference in Final log likelihood with the following command:

```bash
grep "Final LogLikelihood:" *log
```

There are some differences but are they because of the topology?
`--rfdist` computes topological Robinson-Foulds (RF) distances among the trees

We can check this by using the `--rfdist` command to compute the topological Robinson-Foulds (RF) distance among all trees:

```bash
cat *bestTree > mltrees
raxml-ng --rfdist --tree mltrees --prefix RF

# iqtree command:
# 
```

Use `cat` to examine the .rfDistances file.

### Bootstrapping

with the argument `--bootstrap` we activate non-parametric bootstrap analysis. 

```
raxml-ng --bootstrap --msa concatenated.fas --model partitions.txt --bs-trees 10 --prefix T5 --seed $RANDOM --threads 10
```
! 2 minutes with 10 threads

In this case we will only do 10 bootstrap replicates `--bs-trees 10` to save some computations.
In your real analysis you can do 100 if your dataset is very large or even 1000 for smaller datasaets. If you are unsure of how many bootstrap replicates you should do you can use the `--bsconverge` command which performs MRE-based bootstopping test after every 50 replicates, and terminate once the diagnostic statistics drops below the cutoff value. This infact is the default function or raxml-ng.

```
raxml-ng --bootstrap --msa concatenated.fas --model partitions.txt --prefix T6 --seed $RANDOM --threads 2
```

The argument `--support` maps bootstrap values on the ML tree

We can map bootstrap values onto the best-scoring/best-known ML tree. We will use the ML tree obtained in the run T3:

```
raxml-ng --support --tree T3.raxml.bestTree --bs-trees T5.raxml.bootstraps --prefix T7 --threads 2
```

We can use a tree viewer to visualize the ML tree with mapped bootstrap values 

### Running ML search and bootstrap analysis in one step

The `--all` command runs both ML search and bootstrap analysis;

The `--bs-metric` option maps these bootstrap values on the ML tree.

```
raxml-ng --all --msa <DATFILE> --model <MODEL> --prefix T15 --seed 2 --threads 2 --bs-metric fbp,tbe
```

## Branch lengths in partition analysis

The `-brlen` option sets the branch linkage model.

There are three common ways to estimate branch lengths (sometimes called branch linkage modes):

    *linked*: all partitions share a common set of (global) branch lengths. This is the simplest model with fewest parameters (#branches). However, it is often considered too unrealistic, since it is known that genes (or genome regions) evolve at different speeds.
    *unlinked*: each partition has its own, independent set of branch lengths. This model allows for the highest flexibility, but it also introduces a huge number of free parameters (#branches * #partitions), which makes it prone to overfitting.
    *scaled (proportional)*: a global set of branch lengths is estimated like in linked mode, but each partition has an individual scaling factor; per-partition branch lengths are obtained by multiplying the global branch lengths with these individual scalers. This approach is a compromise that allows to model distinct evolutionary rates across partitions while introducing only a moderate number of free parameters (#branches + #partitions).

So far we were assuming the default of raxml which is the `scaled` branch lengths

## Outgroup rooting

The `--outgroup sp1,sp2,..` option specifies outgroups when drawing a tree

The outgroup can be a single taxon or a list of taxa which form a monophyletic group.

_Please note that outgroup rooting is just a drawing option and will not affect tree inference process or score in any way!_

## Topological constraint

`--constraint-tree FILE` option specifies a constraint tree

If the constraint tree is comprehensive (i.e., it includes all taxa found in the MSA), then RAxML will simply resolve polytomies in the way that maximizes the likelihood. Conversely, if some taxa are missing from the constraint, they will be placed freely in the resulting ML tree.

## Work on your own:

Calculate the likelihood score for the following models of DNA evolution: 
Jukes-Cantor (JC), JC with rate heterogeneity (JC+G), GTR (GTR), GTR with the Gamma model of rate heterogeneity, 
but empirical base frequencies (GTR+G+FC), same buth with ML estimate of the base frequencies (GTR+G+FO), 
as previously by with 4 free rates instead of GAMMA-distributed rates (GTR+R4+FO). 
Use the best tree from above and E1-E6 prefixes for these analyses.

Check the results with:

$  grep logLikelihood E*.raxml.log

    What did you find?

Check AIC/BIC scores with

grep "AIC score" E*.raxml.log

    What model had the best (smallest) AIC/BIC score?

3) Does it make more sense to partition by gene or by codon position? (use your best tree to evaluate). Use the best partitioning scheme to infer the ML tree. Does it have a different topology from your original tree.

4) Which of the branch linkage modes has the highest likelihood? Which one should we choose (use your best tree to evaluate). Use the best model to search for the ML tree. Did it change the resulting likelihoods and/or topology?