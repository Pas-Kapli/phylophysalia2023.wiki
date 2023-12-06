## Dataset

For the purpose of this tutorial, our dataset is a subset of baobabs (*Adansonia*) from Karimi et al. (2020).

<img src="https://github.com/Pas-Kapli/phylophysalia2023/blob/main/figs/Karimi2020-Fig2.png" width="900">

As an **outgroup** we use *Scleronema micranthaum*. Below is the subset of species along with the number of individuals. The dataset consists of 100 loci.

<table>
<tr>
<td><b>Species</b></td>
<td><b>Acronym</b></td>
<td><b>Sequences</b></td>
</tr>
<tr>
<td><i>A. digitata</i></td>
<td>Adig</td>
<td>3</td>
</tr>
<td><i>A. grandidierii</i></td>
<td>Agra</td>
<td>2</td>
<tr>
<td><i>A. gregorii</i></td>
<td>Agre</td>
<td>1</td>
</tr>
<tr>
<td><i>A. madagascariensis</i></td>
<td>Amad</td>
<td>2</td>
</tr>
<tr>
<td><i>A. rubrostipa</i></td>
<td>Arub</td>
<td>2</td>
</tr>
<tr>
<td><i>S. micranthaum</i></td>
<td>Smic</td>
<td>1</td>
</tr>
</table>

## Running BPP on the Amazon cloud

Connect to Amazon cloud with your username and .pem file. Make sure you have changed the permission of the .pem file before connecting.

```bash
chmod 600 file.pem
ssh -i file.pem userX@IP
```

If you are running BPP on **your own PC** please follow the [Installation](Installation) instructions to obtain a BPP binary for your operating system and computer architecture.

We will use the following folder structure:
```
`-- DAY-3
    |-- baobab
    |   |-- A00
    |   |   |-- baobab.A00.ctl
    |   |   `-- baobab.A00.msci.ctl
    |   |-- A01
    |   |   `-- baobab.A01.ctl
    |   |-- baobab.map.txt
    |   `-- baobab.phy
    `-- BPP
        `-- A01
            |-- r1
            |   `-- baobab.A01.ctl
            `-- r2
                `-- baobab.A01.ctl

9 directories, 7 files
```

Below are the steps to create the folder structure, download the data files, and copy control files to the folders where we will run BPP:

```bash
# create folder structure
cd
mkdir -p DAY-3/BPP/A01/r{1,2}

# download and extract data files
cd DAY-3
wget https://github.com/Pas-Kapli/phylophysalia2023/raw/main/data/baobab.tar.gz
tar zxvf baobab.tar.gz
rm baobab.tar.gz

# copy control files to the right folders
cd ~/DAY-3/BPP/A01/
cp ../../baobab/A01/baobab.A01.ctl r1
cp ../../baobab/A01/baobab.A01.ctl r2
```

You can check if your folder structure resembles the one described above using the commands:
```bash
cd ~/DAY-3
tree --charset=ascii
```

Now check that the BPP control files in the `DAY-3/BPP/A01/r1` and `DAY-3/BPP/A01/r2` point to the right PHYLIP (sequence alignment) and map files. They should have the following form:

```
 seqfile = ../../../baobab/baobab.phy
Imapfile = ../../../baobab/baobab.map.txt
```

You can check by:
```bash
cd ~/DAY-3/BPP/A01/
cat r1/baobab.A01.ctl
cat r2/baobab.A01.ctl
```
You can use the available editors to open the file, e.g.
```bash
# vi/vim editor
vi r1/baobab.A01.ctl

#emacs
emacs r1/baobab.A01.ctl

# nano or pico
nano r1/baobab.A01.ctl
pico r1/baobab.A01.ctl
```

Note: In case you open the vi/vim editor accidentally and don't know how to get out, press ESC a few times and then type `:q!`.

Finally, run bpp:

```bash
cd ~/DAY-3/BPP/A01/r1
bpp --cfile baobab.A01.ctl
```
If you run into problems with core pinning, or BPP exits with the error: "Error while pinning thread to core." then try running BPP with the `--no-pin` option:

```bash
bpp --no-pin --cfile baobab.A01.ctl
```

Typically, we need to make at least two runs in order to check for convergence. We will compare runs when they finish.

### Synchronization point: Make sure everybody reached this stage
***


## Output screen

Output shown on screen is also logged in the file specified by the `outfile` option in the control file. 
See a sample [output file](https://raw.githubusercontent.com/Pas-Kapli/phylophysalia2023/main/third-day/output/out.baobab.A00.txt) for the Baobab dataset.

**The first part of the output summarizes the input data**. In particular there is a short description of the data for each locus, followed by the alignments in compressed form : i.e. sites with the same likelihood according to the specified substitution model are collapsed into a single site and a weight (number of times observed) is set for each such cluster of sites.

```
Analysis started at: Sun Nov  5 18:11:58 2023
Using BPP version: 4.7.0
Command: /home/xflouris/GIT/bpp/src/bpp --cfile baobab.A01.ctl 

Seed: 1246547361 (randomly generated)

 Locus | Model | Sequences | Length | Ambiguous sites | Compressed | Base freqs 
-------+-------+-----------+--------+-----------------+------------+------------
     1 |  JC69 |        10 |    960 |              12 |         19 |      Fixed 
     2 |  JC69 |        10 |    933 |              72 |         18 |      Fixed 
     3 |  JC69 |        10 |   5945 |            4532 |        103 |      Fixed 
.
.
.
    98 |  JC69 |        10 |   1110 |             231 |         34 |      Fixed 
    99 |  JC69 |        10 |   2487 |            1310 |         65 |      Fixed 
   100 |  JC69 |        10 |   1443 |             612 |         33 |      Fixed 

COMPRESSED ALIGNMENTS

10 19 P
^Age001     TGGTCACAAT TCCTTAXXX
^Adi002     TGGTCACAAT TTTCACXXX
.
.
^Ama018     TGGTCCGTAT TCCCATXXX
^Aga002     TAXTTACTAT TCCCATXGX
905 4 3 17 1 2 1 1 2 2 1 1 3 1 6 1 3 3 3

10 18 P
^Age001     CGCGTACCTG CAACTXXX
^Adi002     CGCGTACCTG TGGGAAAC
.
.
^Ama018     CGTGTGCCTC CAGGAAAC
^Aga002     CACATACCTG CAGGAAAC
777 1 2 5 25 3 1 1 1 1 1 2 1 39 1 70 1 1

.
.
.

Per-locus sequences in data and 'species&tree' tag:
C.File | Data |                Status                | Population
-------+------+--------------------------------------+-----------
     3 |    2 | [OK]                                 | Adig      
     2 |    2 | [OK]                                 | Agra      
     1 |    1 | [OK]                                 | Agre      
     2 |    2 | [OK]                                 | Amad      
     2 |    2 | [OK]                                 | Arub      
     1 |    1 | [OK]                                 | Smic      


Initial MSC density and log-likelihood of observing data:
log-PG0 = 3929.511223   log-L0 = -484327.556732

Distributing workload to threads:
 Thread 0 : loci [ 1 -  26), Patterns/Seqs/Load : 1063 / 250 / 10630
 Thread 1 : loci [26 -  51), Patterns/Seqs/Load : 1034 / 250 / 10340
 Thread 2 : loci [51 -  76), Patterns/Seqs/Load : 1011 / 250 / 10110
 Thread 3 : loci [76 - 101), Patterns/Seqs/Load : 1007 / 250 / 10070
0:00 taken to read and process data..
Restarting timer...
```

The next part provides a description of the values printed on screen during the MCMC run.
BPP prints many values on screen which we can cluster into three categories:
1. The first column is a progress indicator with the percentage of the the completed MCMC run. Negative progress means we are still in the burn-in.
2. The next block of columns shows the acceptance proportions for each activated MCMC move. In our case we have 8 active proposals.
3. The remaining columns indicate information about the chain at that point in the run, e.g. running means for the root theta and tau, sum of gene tree log-densities, and mean log-likelihood.

If `finetune` was set to 1, BPP will optimize step-length values during burn-in, such that acceptance proportions (Pjump) are around 30%.

BPP typically does four rounds of optimization and prints on screen the *Current Pjump* (acceptance proportions for each enabled MCMC move at that step), *Current finetune* (step-length/tuning parameters at that step) and *New finetune* (the new optimized tuning parameter values).

```
-*- Terms index -*-

  Prgs: progress of MCMC run (negative progress means burnin)
  Gage: gene-tree age proposal
  Gspr: gene-tree SPR proposal
   th1: species tree theta proposal  (sliding window)
   thg: species tree theta proposal  (gibbs sampler)
   tau: species tree tau proposal
   mix: mixing proposal
 stree: Sspr (0.8000) & Ssnl (0.2000)
theta1: root node mean theta
  tau1: root node mean tau
log-PG: log-probability of gene trees (MSC)
 log-L: mean log-L of observing data

     |           Acceptance proportions            |
Prgs | Gage Gspr  th1  thg  tau  mix   Sspr   Ssnl | theta1    tau1       log-PG          log-L
----------------------------------------------------------------------------------------------
 -15%  0.34 0.03 0.14 1.00 0.04 0.25 0.0112 0.0000   0.0414  0.0090   3502.79088  -451119.29292  1:01

                      Gage    Gspr     th1     tau     mix lrht  phi   pi qmat alfa mubr nubr mu_i nu_i brte mrte mr_i
Current Pjump:     0.33984 0.03192 0.13636 0.03943 0.24688   -    -    -    -    -    -    -    -    -    -  - - 
Current finetune:  0.02000 0.02000 0.02000 0.02000 0.02000   -    -    -    -    -    -    -    -    -    -  - - 
New finetune:      0.02320 0.00197 0.00854 0.00243 0.01603   -    -    -    -    -    -    -    -    -    -  - - 

 -10%  0.34 0.28 0.18 1.00 0.03 0.33 0.0088 0.0000   0.0390  0.0111   3534.97890  -451072.62067  2:06

                      Gage    Gspr     th1     tau     mix lrht  phi   pi qmat alfa mubr nubr mu_i nu_i brte mrte mr_i
Current Pjump:     0.33818 0.28224 0.17769 0.02730 0.33096   -    -    -    -    -    -    -    -    -    -  - - 
Current finetune:  0.02320 0.00197 0.00854 0.00243 0.01603   -    -    -    -    -    -    -    -    -    -  - - 
New finetune:      0.02675 0.00184 0.00480 0.00021 0.01801   -    -    -    -    -    -    -    -    -    -  - - 

  -5%  0.34 0.30 0.21 1.00 0.17 0.29 0.0276 0.0000   0.0362  0.0128   3552.25420  -451076.22781  3:11

                      Gage    Gspr     th1     tau     mix lrht  phi   pi qmat alfa mubr nubr mu_i nu_i brte mrte mr_i
Current Pjump:     0.33784 0.29664 0.21280 0.17162 0.28628   -    -    -    -    -    -    -    -    -    -  - - 
Current finetune:  0.02675 0.00184 0.00480 0.00021 0.01801   -    -    -    -    -    -    -    -    -    -  - - 
New finetune:      0.03081 0.00181 0.00327 0.00011 0.01706   -    -    -    -    -    -    -    -    -    -  - - 

   0%  0.34 0.30 0.30 1.00 0.31 0.30 0.0319 0.0000   0.0361  0.0128   3545.81158  -451075.26111  4:16

                      Gage    Gspr     th1     tau     mix lrht  phi   pi qmat alfa mubr nubr mu_i nu_i brte mrte mr_i
Current Pjump:     0.33759 0.29942 0.29857 0.30593 0.30468   -    -    -    -    -    -    -    -    -    -  - - 
Current finetune:  0.03081 0.00181 0.00327 0.00011 0.01706   -    -    -    -    -    -    -    -    -    -  - - 
New finetune:      0.03545 0.00181 0.00326 0.00011 0.01737   -    -    -    -    -    -    -    -    -    -  - - 

   5%  0.34 0.30 0.33 1.00 0.31 0.30 0.0275 0.0000   0.0360  0.0129   3565.31782  -451076.34673  5:20
  10%  0.34 0.30 0.33 1.00 0.30 0.30 0.0270 0.0000   0.0358  0.0130   3525.38947  -451077.32279  6:27
  15%  0.34 0.30 0.34 1.00 0.30 0.30 0.0273 0.0000   0.0357  0.0130   3511.04470  -451077.40831  7:37
  20%  0.34 0.30 0.34 1.00 0.31 0.30 0.0263 0.0000   0.0357  0.0130   3541.31648  -451077.72897  8:43
  25%  0.34 0.30 0.35 1.00 0.31 0.30 0.0267 0.0000   0.0357  0.0130   3490.99149  -451078.15368  9:47
  30%  0.34 0.30 0.35 1.00 0.31 0.30 0.0270 0.0000   0.0357  0.0130   3540.13960  -451078.20623  10:51
  35%  0.34 0.30 0.35 1.00 0.31 0.30 0.0277 0.0000   0.0357  0.0130   3562.07204  -451078.04256  11:54
  40%  0.34 0.30 0.35 1.00 0.30 0.30 0.0274 0.0000   0.0358  0.0130   3579.15400  -451077.83537  12:57
  45%  0.34 0.30 0.35 1.00 0.31 0.30 0.0281 0.0000   0.0358  0.0130   3553.45697  -451077.75123  14:01
  50%  0.34 0.30 0.35 1.00 0.31 0.30 0.0284 0.0000   0.0358  0.0130   3551.78101  -451077.96474  15:13
  55%  0.34 0.30 0.35 1.00 0.31 0.30 0.0284 0.0000   0.0357  0.0130   3549.15315  -451077.97159  16:17
  60%  0.34 0.30 0.35 1.00 0.31 0.30 0.0279 0.0000   0.0358  0.0130   3519.65344  -451077.82639  17:25
  65%  0.34 0.30 0.35 1.00 0.31 0.30 0.0275 0.0000   0.0357  0.0130   3573.95068  -451077.91165  18:33
  70%  0.34 0.30 0.36 1.00 0.31 0.30 0.0274 0.0000   0.0357  0.0130   3556.62447  -451077.85928  19:41
  75%  0.34 0.30 0.36 1.00 0.31 0.30 0.0275 0.0000   0.0358  0.0130   3535.42881  -451077.70517  20:52
  80%  0.34 0.30 0.36 1.00 0.31 0.30 0.0277 0.0000   0.0358  0.0130   3553.20440  -451077.82286  22:01
  85%  0.34 0.30 0.36 1.00 0.31 0.30 0.0278 0.0000   0.0358  0.0130   3507.81168  -451077.80744  23:17
  90%  0.34 0.30 0.36 1.00 0.31 0.30 0.0277 0.0000   0.0358  0.0130   3598.85073  -451077.79973  24:29
  95%  0.34 0.30 0.36 1.00 0.31 0.30 0.0278 0.0000   0.0358  0.0130   3569.93103  -451077.91842  25:38
 100%  0.34 0.30 0.36 1.00 0.31 0.30 0.0281 0.0000   0.0358  0.0130   3537.12746  -451077.89897  26:46

26:46 spent in MCMC
```

In the last part of the output, BPP summarizes the MCMC sample. There are four sections:

```
Species in order:
   1. Adig
   2. Agra
   3. Agre
   4. Amad
   5. Arub
   6. Smic

(A) Best trees in the sample (10 distinct trees in all)
    41867  0.41867  0.41867 (((Adig, (Agra, (Amad, Arub))), Agre), Smic);
    34700  0.34700  0.76566 (((Adig, Agre), (Agra, (Amad, Arub))), Smic);
    13043  0.13043  0.89609 ((Adig, ((Agra, (Amad, Arub)), Agre)), Smic);
     3812  0.03812  0.93421 (((Adig, ((Agra, Amad), Arub)), Agre), Smic);
     3736  0.03736  0.97157 (((Adig, Agre), ((Agra, Amad), Arub)), Smic);
     1572  0.01572  0.98729 ((Adig, (((Agra, Amad), Arub), Agre)), Smic);
      588  0.00588  0.99317 (((Adig, ((Agra, Arub), Amad)), Agre), Smic);
      474  0.00474  0.99791 (((Adig, Agre), ((Agra, Arub), Amad)), Smic);
      208  0.00208  0.99999 ((Adig, (((Agra, Arub), Amad), Agre)), Smic);
        1  0.00001  1.00000 (((Adig, Agre), (Agra, (Amad, Smic))), Arub);

(B) Best splits in the sample of trees (11 splits in all)
100000 0.999990  010110
100000 0.999990  111110
 89610 0.896091  000110
 46267 0.462665  110110
 38911 0.389106  101000
 14823 0.148229  011110
  9120 0.091199  010100
  1270 0.012700  010010
     1 0.000010  111101
     1 0.000010  010101
     1 0.000010  000101

(C) Majority-rule consensus tree
((Adig, (Agra, (Amad, Arub) #0.896091) #0.999990, Agre) #0.999990, Smic);

(D) Best tree (or trees from the mastertree file) with support values
(((Adig, (Agra, (Amad, Arub) #0.896091) #0.999990) #0.462665, Agre) #0.999990, Smic);   [P = 0.418666]
```

The 'Species in order:' section will be useful for the Part (B).

**Part (A) lists the best trees in the sample** (species trees) sorted in descending order of their posterior probabilities. There are four columns for each record (tree):
1. The number of times (frequency) the species tree appears in the MCMC sample
2. The posterior probability of the tree, i.e. its frequency over the number of samples in the MCMC file (`nsample`+1).
3. The cumulative posterior probability of all previous (better) trees including the current one, i.e. the sum of posteriors upto that line.
4. The species tree in newick notation.

The two best trees differ on the placement of Agre and are illustrated below:
```
    41867  0.41867  0.41867 (((Adig, (Agra, (Amad, Arub))), Agre), Smic);
    34700  0.34700  0.76566 (((Adig, Agre), (Agra, (Amad, Arub))), Smic);
```
![](https://github.com/Pas-Kapli/phylophysalia2023/blob/main/figs/baobab-A01.png)

The red annotations indicate the differences between the two trees.

**Part (B) shows the best splits in the sample of trees** along with their posterior probabilities. Each split, often referred to as a *bipartition*, is defined by a specific branch in the tree. Removing this branch divides the tree into two distinct components or subgraphs, thereby partitioning the taxa into two distinct sets.
The figure below illustrates the concept of bipartitions (or splits):
 
![](https://github.com/Pas-Kapli/phylophysalia2023/blob/main/figs/tree-5-bipart.png)


Back to the BPP output. There are three columns:
1. The number of times (frequency) the split appears in the MCMC sample. The frequency is computed by constructing bipartitions for each tree in the sample and tallying their occurences.
2. The posterior probability of the split, calculated as the frequency over the number of samples in the MCMC file. It provides a measure of confidence in the observed split.
3. The bipartition in bit-vector format. The bit-vector succinctly indicates the partition that each taxon falls into (either 0 or 1), following the order specified above the Part A output. In this case, the order is of taxa is: Adig, Agra, Agre, Amad, Arub, Smic.
Below you can see the taxon-encoded bipartitions (taxa falling in partition 0 are on the left side of the bipartition).

| Frequency | Posterior probability | Bit-encoded bipartition |     Taxa encoded bipartition     |
| :-------: | :-------------------: | :---------------------: | :------------------------------: |
|  100000   |       0.999990        |        010110           | Adig,Agre,Smic \| Agra,Amad,Arub |
|  100000   |       0.999990        |        111110           | Smic \| Adig,Agra,Agre,Amad,Arub |
|   89610   |       0.896091        |        000110           | Adig,Agra,Agre,Smic \| Amad,Arub |
|   46267   |       0.462665        |        110110           | Agre,Smic \| Adig,Agra,Amad,Arub |
|   38911   |       0.389106        |        101000           | Agra,Amad,Arub,Smic \| Adig,Agre |
|   14823   |       0.148229        |        011110           | Adig,Smic \| Agra,Agre,Amad,Arub |
|    9120   |       0.091199        |        010100           | Adig,Agre,Arub,Smic \| Agra,Amad |
|    1270   |       0.012700        |        010010           | Adig,Agre,Amad,Smic \| Agra,Arub |
|       1   |       0.000010        |        111101           | Adig,Agra,Agre,Amad,Smic \| Arub |
|       1   |       0.000010        |        010101           | Adig,Agre,Arub \| Agra,Amad,Smic |
|       1   |       0.000010        |        000101           | Adig,Agra,Agre,Arub \| Amad,Smic |

**Exercise:** Calculate the RF distance between the two best trees (Tree 1 and Tree 2 in the figure above). 

**Part (C) presents the majority-rule consensus tree** in newick format. This tree is constructed by amalgamating all splits with frequency exceeding 50%. This criterion ensures that only the most robust and well-supported splits contribute to the final consensus tree. However, in cases where the available data do not provide sufficient information, the majority-rule consensus tree might contain multifurcations, which indicate instances where the data lack the necessary detail to resolve the corresponding clades. For example, the first bipartition (010110) tells us that Agra, Amad, and Arub appeared in the same clade in all but one of the samples.

**Part (D) shows the best tree from the MCMC sample file** in newick format and its posterior probability from Part A. This tree is bifurcating as it comes from the sample file, and has support values on each inner node. The support value represents the frequency of the split (Part B) defined by its parental node.

## Sample result files

Below are some results from our runs. 
<table>
<tr>
  <td rowspan=2><b>#</b></td><td colspan=2><b>Long run</b></td><td colspan=2><b>Short run</b></td>
</tr>
<tr>
  <td><b>Output</b></td><td><b>Tarball</b></td><td><b>Output</b></td><td><b>Tarball</b></td>
</tr>
<tr>
  <td>1</td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylophysalia2023/main/third-day/output/out-long/out.long.A01.r1.txt">out.long.A01.r1.txt</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylophysalia2023/main/third-day/output/tgz/A01.long.r1.tar.gz">A01.long.r1.tar.gz</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylophysalia2023/main/third-day/output/out-short/out.short.A01.r1.txt">out.short.A01.r1.txt</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylophysalia2023/main/third-day/output/tgz/A01.short.r1.tar.gz">A01.short.r1.tar.gz</a></td>
</tr>
<tr>
  <td>2</td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylophysalia2023/main/third-day/output/out-long/out.long.A01.r2.txt">out.long.A01.r2.txt</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylophysalia2023/main/third-day/output/tgz/A01.long.r2.tar.gz">A01.long.r2.tar.gz</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylophysalia2023/main/third-day/output/out-short/out.short.A01.r2.txt">out.short.A01.r2.txt</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylophysalia2023/main/third-day/output/tgz/A01.short.r2.tar.gz">A01.short.r2.tar.gz</a></td>
</tr>
<tr>
  <td>3</td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylophysalia2023/main/third-day/output/out-long/out.long.A01.r3.txt">out.long.A01.r3.txt</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylophysalia2023/main/third-day/output/tgz/A01.long.r3.tar.gz">A01.long.r3.tar.gz</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylophysalia2023/main/third-day/output/out-short/out.short.A01.r3.txt">out.short.A01.r3.txt</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylophysalia2023/main/third-day/output/tgz/A01.short.r3.tar.gz">A01.short.r3.tar.gz</a></td>
</tr>
<tr>
  <td>4</td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylophysalia2023/main/third-day/output/out-long/out.long.A01.r4.txt">out.long.A01.r4.txt</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylophysalia2023/main/third-day/output/tgz/A01.long.r4.tar.gz">A01.long.r4.tar.gz</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylophysalia2023/main/third-day/output/out-short/out.short.A01.r4.txt">out.short.A01.r4.txt</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylophysalia2023/main/third-day/output/tgz/A01.short.r4.tar.gz">A01.short.r4.tar.gz</a></td>
</tr>

</table>

#### Next: [Demo 2: A00](Parameter-estimation-under-the-MSC-(Baobab-dataset))