In the next steps, we will perform phylogenetic inference under Maximum likelihood. There are two very popular tools for this task [RAxML-ng](https://github.com/amkozlov/raxml-ng) and [IQtree](https://github.com/iqtree). The two tools are very similar in their core functions and should provide identical results under identical parameters. We will be using RAxML as the main tool for the tutorial but the equivalent IQtree commands will also be provided throughout the exercise (except when there is no correspondence among the two tools). 

```bash
cd phylo
```

## Getting help
`--help` option displays the help menu (you can also run RAxML-NG without parameters).

## Data and Model

We have to specify our data and model in all RAxML-NG commands.
`--msa` <FILE> option (required) specifies alignment

RAxML-NG supports alignments in FASTA and PHYLIP formats. By default, RAxML-NG will try to automatically detect alignment format based on the file contents. 

`--model` <MODEL> option (required) specifies the model of evolution in the case of analysing a single locus. Examples of possible models are GTR+G for nucleotide data, JTT+G for aa data and BIN for binary data.

Our example sequences represent inter-genus relationships and are relatively divergent. In this case, using GTR+G as our model would be a reasonable option. 

## Output
`--prefix` <NAME> option (optional) adds prefix to output files.

RAxML-NG will generate several output files. We will use the `--prefix` <NAME> option to avoid overwriting them.

The main output files that we will be looking into are: 
1. `prefix.raxml.bestTree` which contains the ML tree
2. `prefix.raxml.log` which contains the screen log with all the important information for your run
3. `prefix.raxml.support` the best-scoring ML tree with bootstrap support values
For more details on output files check [here](https://github.com/amkozlov/raxml-ng/wiki/Output:-files-and-settings)

## Checking your data

Use the `--check` command to check/optimize your dataset.

`--check` command checks that the MSA can actually be read and doesn’t contain sites with only undetermined characters or sequences with undetermined characters or duplicate taxon names, etc. etc. If the problems are found, a “cleaned” file is written.

```bash
raxml-ng --check --msa concatenated.fas --model GTR+G --prefix T1
```

## Running ML search

`--search` conducts a heurstic search for the ML tree

By default, `--search` will perform 20 tree searches using 10 random and 10 parsimony-based starting trees, and pick the best-scoring topology. 

```bash
 raxml-ng --msa geneXXX --model GTR+G --prefix T2

# IQTree command:
# iqtree -s geneXXX -m GTR+G -pre T2iq
```

## Outgroup rooting

The `--outgroup sp1,sp2,..` option specifies outgroups when drawing a tree

The outgroup can be a single taxon or a list of taxa which form a monophyletic group.

_Please note that outgroup rooting is just a drawing option and will not affect the tree inference process or score in any way!_

In this case, the outgroup is XXXX and if we want to output rooted phylogenies we would run the analysis:

```bash
 raxml-ng --msa geneXXX --model GTR+G --prefix T3 --outgroup XXXX

# IQTree command:
# iqtree -s geneXXX -m GTR+G -pre T3iq -o XXXX
```
** We will not be using the outgroup option in the rest of the tutorial. **

## Running ML search and bootstrap analysis in one step

The `--all` command runs both ML search and bootstrap analysis;

```bash
raxml-ng --all --msa geneXXX --model GTR+G --bs-trees 100 -prefix T4

# IQTree command:
# iqtree -s geneXXX -m GTR+G -pre T4iq -b 100
```

## Run the same analysis for all alignments

notice that if you do not specify the `-prefix` option the output files will be named after the locus name. 

```bash
for i in *genes; do raxml-ng --all --msa $i --model GTR+G --bs-trees 100; done

# IQTree command:
# for i in *genes; do iqtree -s $i -m GTR+G -pre T4iq -b 100; done
```

Running ML with bootstrap for each of the loci serially (i.e., one after the other with a `for loop`) even though fast, it will still take a long time. If you have several threads available in your computer or server you can use the `parallel` command instead:

```bash

ls *loci > alignment_names.txt

parallel --jobs 20 "raxml-ng --all --msa {} --model GTR+G --bs-trees 100" < alignment_names.txt
```

In the above example, I would run 20 of my analyses at the same time. When each of the initial 20 would finish another one would start running, until there is no other alignment left. 

Given that there are many of us and the computational resources are limited for the workshop we will download the data from XXXhereXXX

```bash
wget XXX
```

Let's now see the average bootstrap support per locus:

```bash
for i in *support; do grep -o ")[0-9][0-9]*:" $i | sed "s/[):]//g" | awk '{ total += $1 } END { print total/NR }' ; done

# IQTree command:
# the same for loop as above but instead of "*support" we would need to use "*contree"
```

**Q: How are the average bootstrap values? Can you imagine the reasons why?**

## Model selection & tree inference

With IQtree it is possible to run model selection before the phylogenetic inference. 
In fact, it is the default action of the program if there is no model flag `-m` in the command.

```bash
iqtree -s XXXlocus
```

for all our alignments:

```bash
for i in *; do iqtree -s XXXX; done
```

The default option in iqtree is to compare the likelihood or BIC/AIC scores among different models assuming a parsimony starting tree. The model with the highest BIC score is selected as the best-fitting model. 

Store the best-fitting model for all your loci:

```bash
grep "Best-fit model" *.log | cut -f 3 -d":" | cut -f2 -d" "
```

Let's now do the model selection but this time using the ML tree that we calculated before and also collect the best-fit models

```bash
iqtree XXXX
grep "Best-fit model" *.log | cut -f 3 -d":" | cut -f2 -d" "
```

Finally, let's do the model selection using a random tree and collect the best-fit models:

```bash
create random trees based on the alignment
iqtree XXXX
grep "Best-fit model" *.log | cut -f 3 -d":" | cut -f2 -d" "
```

**Q: Does the tree used for model selection affect the inference of the best-fitting model?**

