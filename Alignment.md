## Background
Identifying homologous residues across genes entails aligning the genes, through the addition of gaps within the sequences so that, in the final multiple sequence alignment, the residues in each column of the alignment should have descended from the same ancestral residue.

The most commonly used methods adopt the progressive approach, including Muscle, Clustal and MAFFT. These methods first make a rough estimate of how similar each pair of sequences is and use this information to produce an approximate guide tree of relationships between sequences. They then build up the alignment by first aligning the most similar pair of sequences and progressively adding more distantly related sequences, according to the guide tree, to this fixed alignment. The major drawback of this approach is that the alignment errors early on propagate throughout the alignment of all sequences. To address this problem most of these aligners include refinement steps, in which they improve the guide tree and subsequently the alignment.

In this tutorial we will use [mafft](https://mafft.cbrc.jp/alignment/software/) that has been shown across several independent studies to perform consistently better.

## Alignment with mafft

make sure you are in the "alignments" subfolder. There are three major "accuracy-oriented" algorithms for aligning with Mafft:

1. **L-INS-i** (Large - Iterative Refinement method with local pairwise alignment): Combines the local pairwise alignment method with iterative refinement and is recommended for <200 sequences. L-INS-i can align a set of sequences containing sequences flanking around one alignable domain like in the alignment below where 'X's indicate alignable residues, 'o's indicate unalignable residues and '-'s indicate gaps. **In several independent studies comparing different alignment methods, mafft L-INS-i has been shown to be the most accurate in variable conditions.** 

```
ooooooooooooooooooooooooooooooooXXXXXXXXXXX-XXXXXXXXXXXXXXX------------------
--------------------------------XX-XXXXXXXXXXXXXXX-XXXXXXXXooooooooooo-------
------------------ooooooooooooooXXXXX----XXXXXXXX---XXXXXXXooooooooooo-------
--------ooooooooooooooooooooooooXXXXX-XXXXXXXXXX----XXXXXXXoooooooooooooooooo
--------------------------------XXXXXXXXXXXXXXXX----XXXXXXX------------------
```


1. **E-INS-i** (Express - Iterative Refinement method with local pairwise alignment). This approach is suitable for sequences containing large unalignable regions in the middle of the sequences as shown in the alignment below. It is recommended for <200 sequences.

```
oooooooooXXX------XXXXooooooooooo---------------oooooooXXXXXooooooooooooooooo--oooooooooooooooo
---------XXXXX----XXXXoooooooooooooooooooooooooooooooooXXXXX-ooooooooooooooooooooooo-----------
oooooooo-XXXXX----XXXX---------------------------------XXXXX---oooooooooo--oooooooooooo--------
---------XXXXXX---XXXX---------------------------------XXXXX-----------------------------------
---------XXXXXXXXXXXXX---------------------------------XXXXX-----------------------------------
---------XX-------XXXX---------------------------------XXXXX-----------------------------------
```


3. **G-INS-i** (Global - Iterative Refinement method with global pairwise alignment)**: It assumes that the entire regions can be aligned and tries to align them globally using the [Needleman-Wunsch algorithm](https://en.wikipedia.org/wiki/Needleman%E2%80%93Wunsch_algorithm). It is suitable for sequences of similar lengths as shown below. 

```
XXXXXXXXXXX-XXXXXXXXXXXXXXX
XX-XXXXXXXXXXXXXXX-XXXXXXXX
XXXXX----XXXXXXXX---XXXXXXX
XXXXX-XXXXXXXXXX----XXXXXXX
XXXXXXXXXXXXXXXX----XXXXXXX
```

For more details check [here](https://mafft.cbrc.jp/alignment/software/manual/manual.html) and [here](https://mafft.cbrc.jp/alignment/software/algorithms/algorithms.html). 

We will use the L-INS-i algorithm for our alignments:

```bash
# Make sure you are in the "data" repository 
pwd
# This should return:
~/lizard-exercise/data

# If you are in the right folder run mafft

mafft --localpair --maxiterate 1000 --preservecase locus_1.fasta > locus_1.fasta.mafft

# with "--preservecase" we maintain the upper lower case of the sequences, if this is not defined mafft will convert all sequences to lower case.
```

Now let's run mafft for all our loci:

```bash
for i in *fasta; do mafft --localpair --maxiterate 1000 --preservecase $i > $i.mafft; done
mv *mafft ../alignments
cd ../alignments

# Download the alignments if you prefer:
# wget -cO - https://github.com/Pas-Kapli/phylophysalia2023/raw/main/first-day/raxml-gene-trees.tar.gz?raw=true > raxml-gene-trees.tar.gz
# tar -xvzf raxml-gene-trees.tar.gz
# rm raxml-gene-trees.tar.gz
```

Use alan to display one of the alignments in the terminal:

```bash
alan locus_1.fasta.mafft
```

You will now notice that the sequences are now aligned!


## Alignment Filtering

In phylogenetics, we are interested in accurately reconstructing orthologous sequences and often aim to avoid misaligned areas that might assume false site homology that might affect phylogenetic inference. A common strategy is to filter ambiguously aligned regions. Filtering can be based on ad hoc criteria regarding alignment quality such as gappyness and sequence similarity or by retaining only the alignment positions that are robust to changes in alignment parameters. Reports on the impact of alignment trimming on the quality of downstream phylogenetic analysis vary (e.g., [Tan et al., 2015](https://academic.oup.com/sysbio/article/64/5/778/1685763), [Talavera and Castresana, 2007](https://academic.oup.com/sysbio/article/56/4/564/1682121)), and hence trimming using automated pipelines should be used cautiously.

We will follow a very mild trimming approach that aims to remove extremely divergent sequences (for our dataset) and loci with mostly missing data.

**Step 1**: remove sequences with an average of >40% differences from other sequences in the alignment (except for potentially distant outgroups, here "Holaspis_guentheri" and "Mesalina_olivieri_S19"! The two are already coded in the script we use below)

```bash
for i in *mafft; do ../scripts/remove_alien_fasta.py $i 0.4; done
```

**Step 2**: remove sequences that have >50% missing data.

```bash
for i in *filt.txt; do ../scripts/filter_gappy_taxa.py $i 0.5; done
```

**Step 3**: remove columns with no states (all gaps).

```bash
for i in *nogappy; do ../scripts/filter_alignment_empty_columns.py $i; done
```

**Step 4**: remove loci that comprise >50% of columns with missing data.

```bash
for i in *clean0; do ../scripts/identify_nongappy_loci.py $i 0.5; done
```

Tidy up:

```bash
rm *filt.txt *nogappy *clean0
```

mv filtered data to the folder "filtered-alignments"

```bash
mv *keep ../filtered-alignments/
cd ../filtered-alignments/

# Download filtered data if you had trouble creating them
# wget -cO - https://github.com/Pas-Kapli/phylophysalia2023/raw/main/first-day/filtered_alignments.tar.gz?raw=true > filtered_alignments.tar.gz
# tar -xvzf filtered_alignments.tar.gz
# rm filtered_alignments.tar.gz
```
## **Q: How many loci and sequences were removed?**

Next, [Gene Tree reconstruction with Maximum Likelihood](https://github.com/Pas-Kapli/phylophysalia2023/wiki/Gene-tree-Maximum-Likelihood-inference)

[Dataset](https://github.com/Pas-Kapli/phylophysalia2023/wiki/Dataset) | [Alignment](https://github.com/Pas-Kapli/phylophysalia2023/wiki/Alignment) | [Gene-Tree ML Inference](https://github.com/Pas-Kapli/phylophysalia2023/wiki/Gene-tree-Maximum-Likelihood-inference) | [Concatenation ML Inference](https://github.com/Pas-Kapli/phylophysalia2023/wiki/Concatenation%E2%80%90Partitioned-Maximum-Likelihood-inference)