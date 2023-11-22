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
(You can add the `--seed SPECIFIC NUMBER` option for reproducibility.

```bash
 raxml-ng --msa geneXXX --model GTR+G --prefix T2 --threads 2

# IQTree command:
# iqtree -s geneXXX -m GTR+G -pre T2s -T 2
```

## Outgroup rooting

The `--outgroup sp1,sp2,..` option specifies outgroups when drawing a tree

The outgroup can be a single taxon or a list of taxa which form a monophyletic group.

_Please note that outgroup rooting is just a drawing option and will not affect tree inference process or score in any way!_

In this case the outgroup is XXXX and if we want to output rooted phylogenies we would run the analysis:

```bash
 raxml-ng --msa geneXXX --model GTR+G --prefix T2 --threads 2 --outgroup XXXX

# IQTree command:
# iqtree -s geneXXX -m GTR+G -pre T2s -T 2 -o XXXX
```


### Bootstrapping

with the argument `--bootstrap` we activate non-parametric bootstrap analysis. 

```
raxml-ng --bootstrap --msa geneXXX --model GTR_G --bs-trees 100 --prefix T3 --seed $RANDOM --threads 2
```

_In your real analysis you can do even 1000 if it is computationally sensible._

The argument `--support` maps bootstrap values on the ML tree

We can map bootstrap values onto the best-scoring/best-known ML tree. We will use the ML tree obtained in the run T2:

```
raxml-ng --support --tree T2.raxml.bestTree --bs-trees T3.raxml.bootstraps --prefix T4 --threads 2
```

We can use a tree viewer (e.g., figtree or seaview) to visualize the ML tree with mapped bootstrap values 

SEAVIEW FIGURE

### Running ML search and bootstrap analysis in one step

The `--all` command runs both ML search and bootstrap analysis;

```bash
raxml-ng --all --msa geneXXX --model GTR+G --threads 2 --bs-trees 100

# IQTree
# iqtree xxx
```

### Run the same analysis for all our alignments

```bash
for i in *genes; do raxml-ng --all --msa ${i} --model GTR+G --threads 2 --bs-trees 100

# IQTree
# iqtree xxx
```

### Model selection & tree inference

with IQtree it is possible to run model selection prior to the phylogenetic inference. If we don't define the model with the `-m` option IQtree will automatically run model selection prior to the phylogenetic inference. 

```bash
iqtree -s XXX
```

for all our alignments:

```bash
for i in *; do iqtree -s XXX; done
```

Try now with a Maximum likelihood tree instead of a parsimony starting tree:

```bash
for i in *; do iqtree -s XXX -g YYY; done
```

Try also with a random set of trees:

```bash
for i in *; do iqtree -s XXX -g YYY; done
```

** Q: Does the best fitting model change with respect to the starting tree?**