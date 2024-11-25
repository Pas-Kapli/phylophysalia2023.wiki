In the next steps, we will perform phylogenetic inference under Maximum likelihood. There are two very popular tools for this task [RAxML-ng](https://github.com/amkozlov/raxml-ng) and [IQtree](https://github.com/iqtree). The two tools are very similar in their core functions and should provide identical results under identical parameters. The team of RAxML has been focusing more on developing techniques for accelerating the likelihood calculation and covering more efficiently the tree space. The team of IQTree has invested in providing a wider variety of substitution models and auxiliary functions to phylogenetic inference. 

We will be using RAxML as the main tool for the tutorial but the equivalent IQtree commands will also be provided throughout the exercise (except when there is no correspondence among the two tools). 

Move into the "phylo" folder:

```bash
cd ../phylo
```

## Basic commands

### Getting help
`--help` option displays the help menu for both RAxML-ng and IQTree.

### Data and Model

RAxML-NG supports alignments in [FASTA](https://en.wikipedia.org/wiki/FASTA_format) and [PHYLIP](https://en.wikipedia.org/wiki/PHYLIP) formats. IQTree also accepts [NEXUS](https://en.wikipedia.org/wiki/Nexus_file)

Selecting a suitable substitution model is not a straightforward task. The conventional approach involves employing automated model selection methods that maximize the likelihood of a given topology. Despite being a widely adopted practice in phylogenetic inference, some studies challenge this practice and show that for nucleotide data using the most complex model (GTR+G) is expected to be as efficient as using the best fitting model based on model selection ([Abadi et al., 2019](https://www.nature.com/articles/s41467-019-08822-w), [Darriba and Posada, 2015](https://www.biorxiv.org/content/10.1101/023978v2)).

For amino acid data, model selection is even less straightforward given our poor understanding of amino acid exchangeability rules and thus the use of empirical matrices. Recent studies show that automated aa model selection is not necessarily associated with phylogenetic tree accuracy ([Spielman, 2020](https://academic.oup.com/mbe/article/37/7/2110/5810088)) while [Del Amparo and Arenas, 2022](https://academic.oup.com/mbe/article/39/7/msac144/6628884?login=true) showed that using the best fitting aa model leads to more accurate reconstruction of ancestral states. 

Our example sequences represent inter-genus relationships and are relatively divergent. In this case, using GTR+G as our model would be a reasonable option. In an empirical dataset like here we cannot possibly evaluate the effect of the model specification on the resulting phylogeny because we don't know the true relationships. We can however assess whether the model selection makes a difference. 


## Running ML search

```bash
mkdir first
cd first
iqtree2 -s ../../filtered_alignments/locus_1.fasta.mafft.filtered -m GTR+G -pre T2iq

#RAxML-ng command:
raxml-ng --msa ../../filtered_alignments/locus_1.fasta.mafft.filtered --model GTR+G --prefix T2
```

This run produced six output files for IQTree:
1) `T2iq.treefile`: Best-scoring ML tree
2) `T2iq.bionj`: Starting tree(s) used for ML inference
3) `T2iq.log`: Screen log
4) `T2iq.iqtree`: Provides information about the alignment, the optimised substitution model parameters and the ML tree - also includes information for simulating similar alignments with iqtree2
5) `T2iq.mldist`: Pairwise distance matrix 
6) `T2iq.ckp.gz`: checkpoint file for resuming analysis

**Q: Check out the T2iq.treefile with seaview or figtree, does it look like an easy or difficult phylogeny to resolve?**

Let's run it for all our alignments
```bash
cd ../
mkdir all-GTR
cd all-GTR
for i in ../../filtered_alignments/locus_*.filtered; do iqtree2 -s $i -m GTR+G; done
mv ../../filtered_alignments/*.filtered.* .
```

***

## Model selection & tree inference

With IQtree it is possible to run model selection before the phylogenetic inference. 
In fact, it is the default action of the `IQTree` program if there is no model flag (`-m`) specified in the command.

Let's run ML search with model selection for all our alignments:

```bash
cd ../
mkdir all-modeltest
for i in ../../filtered_alignments/locus_*.filtered; do iqtree2 -s $i; done
mv ../../filtered_alignments/*.filtered.* .
```

Check one of the *.log files with a terminal editor nano/pico/vi
```
nano locus_1.fasta.mafft.filtered.log
```

**Q: What is the preferred model?**

The default option in iqtree is to compare the likelihood or BIC/AIC scores among different models assuming a parsimony starting tree. The model with the highest BIC score is selected as the best-fitting model. 

Store the best-fitting model for all your loci:

```bash
grep "Best-fit model" *.log | cut -f 3 -d":" | cut -f2 -d" " > best-models.txt
```

## Compare gene-trees from the two runs

```
cd ..
mkdir compare-gene-trees
cd compare-gene-trees
ls ../../filtered_alignments/*filtered > alig-names.txt
for i in `cat alig-names.txt`; do iqtree2 -rf ../all-GTR/$i*treefile ../all-modeltest/$i.treefile -pre $i; done
grep Tree0 *rfdist
```


**Q: What do you think might be happening?**

***

### Running ML search and bootstrap analysis in one step

The `--all` command runs both ML search and bootstrap analysis;

```bash
cd ../
mkdir bootstrap
cd bootstrap
iqtree2 -s ../../filtered_alignments/locus_1.fasta.mafft.filtered -m GTR+G -pre T4iq -b 100

#RAxML-ng command:
raxml-ng --all --msa ../../filtered_alignments/locus_1.fasta.mafft.filtered --model GTR+G --bs-trees 100 -prefix T4
```

### Additional output files when including bootstrap:

1) prefix.boottrees: Trees inferred for each bootstrap replicate
2) prefix.contree: Best-scoring ML tree with bootstrap support values

**Q: Check your T4iq.contree file does it seem like a well supported phylogeny?**
**Q: How do you think of the tree comparisons earlier with respect to the substitution model given this information?** 


***

### Run the same analysis for all alignments

Note that if you do not specify the `-prefix` option the output files will be named after the locus name. In means that by using the following command our results will be in the "../filtered-alignments" folder!

```bash
#for i in ../filtered-alignments/*keep; do raxml-ng --all --msa $i --model GTR+G --bs-trees 100; done
#mv ../filtered-alignments/*.raxml.* .

# IQTree command:
# for i in ../filtered-alignments/*keep; do iqtree -s $i -m GTR+G -pre T4iq -b 100; done
#mv ../filtered-alignments/*.raxml.* .
```

Running ML with bootstrap for each of the loci serially (i.e., one after the other with a `for loop`) even though fast, will still take a long time. If you have several CPUs available in your computer or server you can use the `parallel` command instead:

```bash
#Store in a file the names of the input files
#ls ../filtered-alignments/*keep > alignment_names.txt

#Execute all the analyses in parallel
#parallel --jobs 36 "raxml-ng --all --msa {} --model GTR+G --bs-trees 100" < alignment_names.txt
#mv ../filtered-alignments/*.raxml.* .
```

Assuming you have a lot of CPUs available, the above `parallel` command will execute 36 of the analyses at the same time. BUT be careful! RAxML-ng optimizes the number of threads to use for each dataset.. if you do not specify the number of threads yourself it might overwhelm your machine. To restrict the number of threads use the options `--threads` and `--workers`:

```
# Execute all the analyses in parallel with a single thread each
#parallel --jobs 36 "raxml-ng --all --msa {} --model GTR+G --bs-trees 100 --threads 1 --workers 1" < alignment_names.txt

#mv ../filtered-alignments/*.raxml.* .
```

!!!**Given that there are many of us and the computational resources are limited for the workshop we will download the data**

```bash
wget -cO - https://github.com/Pas-Kapli/phylophysalia2023/raw/main/first-day/raxml-gene-trees.tar.gz?raw=true > raxml-gene-trees.tar.gz
tar -xvzf raxml-gene-trees.tar.gz
rm raxml-gene-trees.tar.gz
```

Let's now see the average bootstrap support per locus:

```bash
for i in *support; do grep -o ")[0-9][0-9]*:" $i | sed "s/[):]//g" | awk '{ total += $1 } END { print total/NR }' ; done

# IQTree command:
# the same for loop as above but instead of "*support" we would need to use "*contree"
```

**Q: How are the average bootstrap values? Can you imagine the reasons why?**

### Tidy up your folder

```bash
# Create a new directory named "raxml-gene-trees"
mkdir raxml-gene-trees

# Move the raxml output files in the new folder
mv *.raxml.* raxml-gene-trees
```

***


[Dataset](https://github.com/Pas-Kapli/phylophysalia2023/wiki/Dataset) | [Alignment](https://github.com/Pas-Kapli/phylophysalia2023/wiki/Alignment) | [Gene-Tree ML Inference](https://github.com/Pas-Kapli/phylophysalia2023/wiki/Gene-tree-Maximum-Likelihood-inference) | [Concatenation ML Inference](https://github.com/Pas-Kapli/phylophysalia2023/wiki/Concatenation%E2%80%90Partitioned-Maximum-Likelihood-inference)
