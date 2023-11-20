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

Step 4: remove loci that comprise >50% of columns with missing data.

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
