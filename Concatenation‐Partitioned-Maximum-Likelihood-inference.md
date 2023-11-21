# Partitioned analysis

## Concatenate filtered data

Thomas script for concatenating sequences

Check alignment size...

## Partition file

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

## Branch lengths in partition analysis

The `-brlen` option sets the branch linkage model.

There are three common ways to estimate branch lengths (sometimes called branch linkage modes):

    
**linked**: all partitions share a common set of (global) branch lengths. This is the simplest model with fewest parameters (#branches). However, it is often considered too unrealistic, since it is known that genes (or genome regions) evolve at different speeds.

**scaled (proportional)**: a global set of branch lengths is estimated like in linked mode, but each partition has an individual scaling factor; per-partition branch lengths are obtained by multiplying the global branch lengths with these individual scalers. This approach is a compromise that allows to model distinct evolutionary rates across partitions while introducing only a moderate number of free parameters (#branches + #partitions).

**unlinked**: each partition has its own, independent set of branch lengths. This model allows for the highest flexibility, but it also introduces a huge number of free parameters (#branches * #partitions), which makes it prone to overfitting.
    

So far we were assuming the default of raxml which is the `scaled` branch lengths

```
COMMANDS FOR CONCAT ANALYSIS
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