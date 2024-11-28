## Running BPP

We will estimate **divergence times** and **population size** parameters using Tree 1 from the A01 analysis:
![](https://github.com/Pas-Kapli/phylophysalia2023/blob/main/figs/tree1.png)

Connect to the Amazon cloud using your username and the .pem file. Make sure you have adjusted the .pem file permissions before connecting.

```bash
chmod 600 file.pem
ssh -i file.pem userX@IP
```

If you are running BPP on your local computer, follow the [Installation](https://github.com/Pas-Kapli/phylophysalia2023/wiki/Installation) instructions to obtain a BPP binary compatible with your operating system and computer architecture.

We will use the following folder structure:
```
|-- baobab
|   |-- A00
|   |   |-- baobab.A00.ctl
|   |   `-- baobab.A00.msci.ctl
|   |-- A01
|   |   `-- baobab.A01.ctl
|   |-- baobab.map.txt
|   `-- baobab.phy
`-- BPP
    |-- A00
    |   |-- r1
    |   |   `-- baobab.A00.ctl
    |   `-- r2
    |       `-- baobab.A00.ctl
    `-- A01
        |-- r1
        |   `-- baobab.A01.ctl
        `-- r2
            `-- baobab.A01.ctl

10 directories, 9 files
```
The steps below outline how to create the folder structure and copy the control files into the appropriate directories for running BPP. The section for downloading and extracting data files is commented out, as this step has already been completed.

```bash
# create folder structure
cd
mkdir -p DAY-3/BPP/A00/r{1,2}

# download and extract data files (we already did this)
# cd DAY-3
# wget https://github.com/Pas-Kapli/phylophysalia2023/raw/main/data/baobab.tar.gz
# tar zxvf baobab.tar.gz
# rm baobab.tar.gz

# copy control files to the right folders
cd ~/DAY-3/BPP/A00/
cp ../../baobab/A00/baobab.A00.ctl r1
cp ../../baobab/A00/baobab.A00.ctl r2
```
To verify that your folder structure matches the one described above, use the following commands:

```bash
cd ~/DAY-3
tree --charset=ascii
```

Ensure that the BPP control files in `DAY-3/BPP/A00/r1` and `DAY-3/BPP/A00/r2` reference the correct PHYLIP (sequence alignment) and map files. The `seqfile` and `imapfile` fields should follow the structure shown below:

```
 seqfile = ../../../baobab/baobab.phy
Imapfile = ../../../baobab/baobab.map.txt
```
You can confirm this by running the following commands:

```bash
cd ~/DAY-3/BPP/A00/
cat r1/baobab.A00.ctl
cat r2/baobab.A00.ctl
```

You can open the file using any of the available editors, such as:
```bash
# vi/vim editor
vi baobab.A00.ctl

# emacs editor
emacs baobab.A00.ctl

# nano or pico editor
nano baobab.A00.ctl
pico baobab.A00.ctl
```
**Note:** If you accidentally open the `vi` or `vim` editor and are unsure how to exit, press `ESC` a few times and then type `:q!` to quit without saving.


Finally, to run BPP, use the following commands:

```bash
cd ~/DAY-3/BPP/A00/r1
bpp --cfile baobab.A00.ctl
```

If you encounter issues with core pinning or see the error message: "Error while pinning thread to core." try running BPP with the `--no-pin` option:

```bash
bpp --no-pin --cfile baobab.A00.ctl
```
We need to run at least two analyses in order to check for convergence. We will compare runs when they finish.


### :zzz: Synchronization point: Make sure everybody reached this stage :zzz:
***

## Output screen

The output displayed on the screen is also saved in a file named according to the `jobname` option specified in the control file, with a `.txt` extension. For instance, if `jobname = long-run`, the output file will be named `long-run.txt`. See a sample [output file](https://raw.githubusercontent.com/Pas-Kapli/phylophysalia2023/main/third-day/output/out.baobab.A00.txt) for the Baobab dataset.


**Important note:** The output shown here will differ from the output of your run. The discrepancies can be attributed to several factors. One major reason is the variance due to different seeds used for the pseudorandom number generator. However, a more crucial distinction lies in the scale of the runs. The output presented here is from a run with the following settings:
```
burnin = 50000
sampfreq = 5
nsample = 100000
```
This configuration results in a total of `burnin + sampfreq * nsample = 550,000` MCMC steps, with 100,000 samples stored in the MCMC file. In contrast, your current runs are smaller in scale, with settings:

```
burnin = 50000
sampfreq = 2
nsample = 50000
```
This corresponds to 150,000 MCMC steps, with 50,000 samples stored.


**The first part of the output provides a summary of the input data**. It includes a brief description of the data for each locus, followed by the alignments in compressed form. In this compressed format, sites with identical likelihoods according to the specified substitution model are collapsed into a single site, and a weight (the number of times observed) is assigned to each cluster of such sites.

```
Analysis started at: Mon Nov  6 00:06:43 2023
Using BPP version: 4.7.0
Command: /home3/tomas/GIT/bpp/src/bpp --cfile baobab.A00.ctl 

Seed: 952213885 (randomly generated)

 Locus | Model | Sequences | Length | Ambiguous sites | Compressed | Base freqs 
-------+-------+-----------+--------+-----------------+------------+------------
     1 |  JC69 |        10 |    960 |              12 |         19 |      Fixed 
     2 |  JC69 |        10 |    933 |              72 |         18 |      Fixed 
     3 |  JC69 |        10 |   5945 |            4532 |        103 |      Fixed 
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
log-PG0 = 3824.213450   log-L0 = -476622.614079

Distributing workload to threads:
 Thread 0 : loci [ 1 -  26), Patterns/Seqs/Load : 1063 / 250 / 10630
 Thread 1 : loci [26 -  51), Patterns/Seqs/Load : 1034 / 250 / 10340
 Thread 2 : loci [51 -  76), Patterns/Seqs/Load : 1011 / 250 / 10110
 Thread 3 : loci [76 - 101), Patterns/Seqs/Load : 1007 / 250 / 10070
0:00 taken to read and process data..
Restarting timer...
```

**The next part provides a description of the values printed on screen during the MCMC run**.
BPP prints several values on the screen, which we can grouped into three categories:
1. **Progress Indicator:** The first column shows the percentage of the completed MCMC run. A negative value indicates that the burn-in phase is still ongoing.
2. **Acceptance Proportions:** The following set of columns displays the acceptance proportions for each active MCMC move. In our case, there are six active proposals.
3. **Chain Information:** The remaining columns provide details about the chain at that point in the run. This includes running means for three thetas and three taus, the sum of gene tree log-densities, and the mean log-likelihood.

If the `finetune` option is set to 1, BPP will optimize the step-length values during burn-in to ensure that acceptance proportions (Pjump) are around 30%.

BPP typically performs four rounds of optimization, during which it prints the following on the screen: 
- **Current Pjump:** The acceptance proportions for each active MCMC move at that step.
- **Current finetune**: The step-length/tuning parameters at that step..
- **New finetune**: The newly optimized tuning parameter values.



```
-*- Terms index -*-

  Prgs: progress of MCMC run (negative progress means burnin)
  Gage: gene-tree age proposal
  Gspr: gene-tree SPR proposal
   th1: species tree theta proposal  (sliding window)
   thg: species tree theta proposal  (gibbs sampler)
   tau: species tree tau proposal
   mix: mixing proposal
theta1: mean theta of node 1
theta2: mean theta of node 2
theta3: mean theta of node 4
  tau1: mean tau of node 6
  tau2: mean tau of node 7
  tau3: mean tau of node 8
log-PG: log-probability of gene trees (MSC)
 log-L: mean log-L of observing data

     |    Acceptance proportions     |
Prgs | Gage Gspr  th1  thg  tau  mix | theta1 theta2 theta3    tau1   tau2   tau3       log-PG          log-L
-------------------------------------------------------------------------------------------------------------
 -15%  0.34 0.03 0.13 1.00 0.04 0.25   0.0060 0.0051 0.0043  0.0100 0.0055 0.0052   3513.47094  -451089.01102  1:08

                      Gage    Gspr     th1     tau     mix lrht  phi   pi qmat alfa mubr nubr mu_i nu_i brte mrte mr_i
Current Pjump:     0.33759 0.03236 0.12607 0.03700 0.24720   -    -    -    -    -    -    -    -    -    -  - - 
Current finetune:  0.02000 0.02000 0.02000 0.02000 0.02000   -    -    -    -    -    -    -    -    -    -  - - 
New finetune:      0.02301 0.00200 0.00788 0.00228 0.01606   -    -    -    -    -    -    -    -    -    -  - - 

 -10%  0.34 0.28 0.18 1.00 0.03 0.33   0.0061 0.0053 0.0044  0.0119 0.0050 0.0049   3536.03630  -451073.65292  2:14

                      Gage    Gspr     th1     tau     mix lrht  phi   pi qmat alfa mubr nubr mu_i nu_i brte mrte mr_i
Current Pjump:     0.33810 0.28083 0.17733 0.03303 0.32936   -    -    -    -    -    -    -    -    -    -  - - 
Current finetune:  0.02301 0.00200 0.00788 0.00228 0.01606   -    -    -    -    -    -    -    -    -    -  - - 
New finetune:      0.02653 0.00185 0.00442 0.00023 0.01793   -    -    -    -    -    -    -    -    -    -  - - 

  -5%  0.34 0.30 0.26 1.00 0.14 0.28   0.0059 0.0053 0.0044  0.0130 0.0049 0.0048   3526.57387  -451076.46508  3:18

                      Gage    Gspr     th1     tau     mix lrht  phi   pi qmat alfa mubr nubr mu_i nu_i brte mrte mr_i
Current Pjump:     0.33761 0.29511 0.26157 0.13730 0.28200   -    -    -    -    -    -    -    -    -    -  - - 
Current finetune:  0.02653 0.00185 0.00442 0.00023 0.01793   -    -    -    -    -    -    -    -    -    -  - - 
New finetune:      0.03053 0.00182 0.00378 0.00010 0.01670   -    -    -    -    -    -    -    -    -    -  - - 

   0%  0.34 0.30 0.28 1.00 0.32 0.31   0.0059 0.0053 0.0044  0.0129 0.0049 0.0048   3536.73701  -451076.68153  4:22

                      Gage    Gspr     th1     tau     mix lrht  phi   pi qmat alfa mubr nubr mu_i nu_i brte mrte mr_i
Current Pjump:     0.33587 0.29833 0.27964 0.31789 0.31368   -    -    -    -    -    -    -    -    -    -  - - 
Current finetune:  0.03053 0.00182 0.00378 0.00010 0.01670   -    -    -    -    -    -    -    -    -    -  - - 
New finetune:      0.03491 0.00180 0.00349 0.00011 0.01759   -    -    -    -    -    -    -    -    -    -  - - 

   5%  0.33 0.30 0.35 1.00 0.30 0.29   0.0059 0.0053 0.0043  0.0128 0.0049 0.0048   3555.58227  -451077.09710  5:26
  10%  0.33 0.30 0.35 1.00 0.30 0.29   0.0059 0.0053 0.0044  0.0129 0.0049 0.0048   3546.44837  -451076.68043  6:31
  15%  0.33 0.30 0.35 1.00 0.30 0.29   0.0059 0.0053 0.0044  0.0129 0.0049 0.0048   3545.39464  -451076.76160  7:36
  20%  0.33 0.30 0.35 1.00 0.30 0.29   0.0059 0.0053 0.0044  0.0128 0.0049 0.0048   3543.40458  -451076.65899  8:42
  25%  0.33 0.30 0.35 1.00 0.29 0.29   0.0059 0.0052 0.0044  0.0129 0.0049 0.0048   3567.25507  -451076.93263  9:47
  30%  0.33 0.30 0.35 1.00 0.29 0.29   0.0059 0.0052 0.0044  0.0129 0.0049 0.0048   3544.00138  -451077.17968  10:52
  35%  0.33 0.30 0.35 1.00 0.30 0.29   0.0059 0.0052 0.0044  0.0129 0.0049 0.0048   3542.69474  -451077.37378  11:57
  40%  0.33 0.30 0.35 1.00 0.30 0.29   0.0059 0.0052 0.0044  0.0129 0.0049 0.0048   3512.85758  -451077.47302  13:03
  45%  0.33 0.30 0.35 1.00 0.30 0.29   0.0059 0.0052 0.0044  0.0129 0.0049 0.0048   3522.45151  -451077.38527  14:10
  50%  0.33 0.30 0.35 1.00 0.29 0.30   0.0059 0.0052 0.0044  0.0129 0.0049 0.0048   3511.65233  -451077.05796  15:13
  55%  0.33 0.30 0.35 1.00 0.29 0.30   0.0059 0.0052 0.0044  0.0128 0.0049 0.0048   3533.60348  -451076.96760  16:15
  60%  0.33 0.30 0.35 1.00 0.30 0.29   0.0059 0.0052 0.0044  0.0128 0.0049 0.0048   3522.16591  -451077.02154  17:19
  65%  0.33 0.30 0.35 1.00 0.30 0.29   0.0059 0.0052 0.0044  0.0129 0.0049 0.0048   3543.39107  -451077.04384  18:21
  70%  0.33 0.30 0.35 1.00 0.30 0.29   0.0059 0.0052 0.0044  0.0129 0.0049 0.0048   3504.97695  -451077.06037  19:24
  75%  0.33 0.30 0.35 1.00 0.30 0.29   0.0059 0.0052 0.0044  0.0129 0.0049 0.0048   3548.66906  -451077.08061  20:27
  80%  0.33 0.30 0.35 1.00 0.30 0.29   0.0059 0.0052 0.0044  0.0129 0.0049 0.0048   3552.75907  -451077.14070  21:29
  85%  0.33 0.30 0.35 1.00 0.30 0.29   0.0059 0.0052 0.0044  0.0129 0.0049 0.0048   3545.44216  -451077.07879  22:33
  90%  0.33 0.30 0.35 1.00 0.30 0.29   0.0059 0.0052 0.0044  0.0129 0.0049 0.0048   3549.18279  -451077.10964  23:37
  95%  0.33 0.30 0.35 1.00 0.30 0.29   0.0059 0.0052 0.0044  0.0129 0.0049 0.0048   3522.05890  -451077.12123  24:40
 100%  0.33 0.30 0.35 1.00 0.30 0.29   0.0059 0.0052 0.0044  0.0129 0.0049 0.0048   3521.33324  -451077.13748  25:42

25:42 spent in MCMC
```

```
          theta_1Adig	theta_2Agra	theta_4Amad	theta_5Arub	theta_7AdigAgraAmadArubAgreSmic	theta_8AdigAgraAmadArubAgre	theta_9AdigAgraAmadArub	theta_10AgraAmadArub	theta_11AmadArub	tau_7AdigAgraAmadArubAgreSmic	tau_8AdigAgraAmadArubAgre	tau_9AdigAgraAmadArub	tau_10AgraAmadArub	tau_11AmadArub	lnL
mean      0.005903  0.005248  0.004395  0.006183  0.035956  0.022736  0.011541  0.015142  0.011021  0.012880  0.004930  0.004816  0.003641  0.003271  -451077.088430
median    0.005857  0.005201  0.004357  0.006110  0.035832  0.022684  0.007817  0.014844  0.008779  0.012873  0.004931  0.004822  0.003635  0.003282  -451076.707000
S.D       0.000690  0.000659  0.000534  0.000820  0.003042  0.001654  0.012374  0.004327  0.008547  0.000723  0.000180  0.000179  0.000211  0.000225  24.197208
min       0.003777  0.003336  0.002664  0.003598  0.021963  0.016924  0.000996  0.002038  0.000844  0.010309  0.004171  0.003897  0.002857  0.002237  -451207.779000
max       0.010120  0.008940  0.007184  0.011207  0.051209  0.031216  0.178112  0.051367  0.117666  0.015766  0.005637  0.005501  0.004621  0.004109  -450981.902000
2.5%      0.004700  0.004082  0.003471  0.004786  0.030362  0.019672  0.002166  0.007404  0.002342  0.011500  0.004575  0.004445  0.003246  0.002799  -451125.431000
97.5%     0.007411  0.006681  0.005546  0.008002  0.042274  0.026145  0.047613  0.024576  0.031816  0.014271  0.005281  0.005148  0.004073  0.003682  -451030.867000
2.5%HPD   0.004575  0.004020  0.003402  0.004673  0.030063  0.019547  0.001265  0.006924  0.001329  0.011490  0.004564  0.004462  0.003224  0.002815  -451124.320000
97.5%HPD  0.007245  0.006598  0.005455  0.007842  0.041887  0.025986  0.033450  0.023936  0.026240  0.014258  0.005269  0.005161  0.004049  0.003694  -451029.866000
ESS*      7431.920514  5853.196876  3649.946752  9035.238659  1711.978334  2771.828871  513.927033  1981.648710  970.688817  325.883609  824.688770  1184.962171  1128.433561  2819.888803  6774.139520
Eff*      0.074319  0.058532  0.036499  0.090352  0.017120  0.027718  0.005139  0.019816  0.009707  0.003259  0.008247  0.011850  0.011284  0.028199  0.067741
List of nodes, taus and thetas:
Node (+1)       Tau      Theta    Label
0          0.000000   0.005903    Adig
1          0.000000   0.005248    Agra
2          0.000000  -1.000000    Agre
3          0.000000   0.004395    Amad
4          0.000000   0.006183    Arub
5          0.000000  -1.000000    Smic
6          0.012880   0.035956    AdigAgraAmadArubAgreSmic
7          0.004930   0.022736    AdigAgraAmadArubAgre
8          0.004816   0.011541    AdigAgraAmadArub
9          0.003641   0.015142    AgraAmadArub
10         0.003271   0.011021    AmadArub
```
![](https://github.com/Pas-Kapli/phylophysalia2023/blob/main/figs/baobab.A00.png)

<table>
  <tr>
  <td>&nbsp;</td>
  <td><b>theta_1</b></td>
  <td><b>theta_2</b></td>
  <td><b>theta_4</b></td>
  <td><b>theta_5</b></td>
  <td><b>theta_7</b></td>
  <td><b>theta_8</b></td>
  <td><b>theta_9</b></td>
  <td><b>theta_10</b></td>
  <td><b>theta_11</b></td>
  <td><b>tau_7</b></td>
  <td><b>tau_8</b></td>
  <td><b>tau_9</b></td>
  <td><b>tau_10</b></td>
  <td><b>tau_11</b></td>
  </tr>
  <tr>
  <td><b>mean</b></td>
  <td>0.005903</td>
  <td>0.005248</td>
  <td>0.004395</td>
  <td>0.006183</td>
  <td>0.035956</td>
  <td>0.022736</td>
  <td>0.011541</td>
  <td>0.015142</td>
  <td>0.011021</td>
  <td>0.012880</td>
  <td>0.004930</td>
  <td>0.004816</td>
  <td>0.003641</td>
  <td>0.003271</td>
  </tr>
  <tr>
  <td><b>median</b></td>
  <td>0.005857</td>
  <td>0.005201</td>
  <td>0.004357</td>
  <td>0.006110</td>
  <td>0.035832</td>
  <td>0.022684</td>
  <td>0.007817</td>
  <td>0.014844</td>
  <td>0.008779</td>
  <td>0.012873</td>
  <td>0.004931</td>
  <td>0.004822</td>
  <td>0.003635</td>
  <td>0.003282</td>
  </tr>
  <tr>
  <td><b>S.D</b></td>
  <td>0.000690</td>
  <td>0.000659</td>
  <td>0.000534</td>
  <td>0.000820</td>
  <td>0.003042</td>
  <td>0.001654</td>
  <td>0.012374</td>
  <td>0.004327</td>
  <td>0.008547</td>
  <td>0.000723</td>
  <td>0.000180</td>
  <td>0.000179</td>
  <td>0.000211</td>
  <td>0.000225</td>
  </tr>
  <tr>
  <td><b>min</b></td>
  <td>0.003777</td>
  <td>0.003336</td>
  <td>0.002664</td>
  <td>0.003598</td>
  <td>0.021963</td>
  <td>0.016924</td>
  <td>0.000996</td>
  <td>0.002038</td>
  <td>0.000844</td>
  <td>0.010309</td>
  <td>0.004171</td>
  <td>0.003897</td>
  <td>0.002857</td>
  <td>0.002237</td>
  </tr>
  <tr>
  <td><b>max</b></td>
  <td>0.010120</td>
  <td>0.008940</td>
  <td>0.007184</td>
  <td>0.011207</td>
  <td>0.051209</td>
  <td>0.031216</td>
  <td>0.178112</td>
  <td>0.051367</td>
  <td>0.117666</td>
  <td>0.015766</td>
  <td>0.005637</td>
  <td>0.005501</td>
  <td>0.004621</td>
  <td>0.004109</td>
  </tr>
  <tr>
  <td><b>2.5%</b></td>
  <td>0.004700</td>
  <td>0.004082</td>
  <td>0.003471</td>
  <td>0.004786</td>
  <td>0.030362</td>
  <td>0.019672</td>
  <td>0.002166</td>
  <td>0.007404</td>
  <td>0.002342</td>
  <td>0.011500</td>
  <td>0.004575</td>
  <td>0.004445</td>
  <td>0.003246</td>
  <td>0.002799</td>
  </tr>
  <tr>
  <td><b>97.5%</b></td>
  <td>0.007411</td>
  <td>0.006681</td>
  <td>0.005546</td>
  <td>0.008002</td>
  <td>0.042274</td>
  <td>0.026145</td>
  <td>0.047613</td>
  <td>0.024576</td>
  <td>0.031816</td>
  <td>0.014271</td>
  <td>0.005281</td>
  <td>0.005148</td>
  <td>0.004073</td>
  <td>0.003682</td>
  </tr>
  <tr>
  <td><b>2.5%HPD</b></td>
  <td>0.004575</td>
  <td>0.004020</td>
  <td>0.003402</td>
  <td>0.004673</td>
  <td>0.030063</td>
  <td>0.019547</td>
  <td>0.001265</td>
  <td>0.006924</td>
  <td>0.001329</td>
  <td>0.011490</td>
  <td>0.004564</td>
  <td>0.004462</td>
  <td>0.003224</td>
  <td>0.002815</td>
  </tr>
  <tr>
  <td><b>97.5%HPD</b></td>
  <td>0.007245</td>
  <td>0.006598</td>
  <td>0.005455</td>
  <td>0.007842</td>
  <td>0.041887</td>
  <td>0.025986</td>
  <td>0.033450</td>
  <td>0.023936</td>
  <td>0.026240</td>
  <td>0.014258</td>
  <td>0.005269</td>
  <td>0.005161</td>
  <td>0.004049</td>
  <td>0.003694</td>
  </tr>
  <tr>
  <td><b>ESS</b></td>
  <td>7431.920514</td>
  <td>5853.196876</td>
  <td>3649.946752</td>
  <td>9035.238659</td>
  <td>1711.978334</td>
  <td>2771.828871</td>
  <td>513.927033</td>
  <td>1981.648710</td>
  <td>970.688817</td>
  <td>325.883609</td>
  <td>824.688770</td>
  <td>1184.962171</td>
  <td>1128.433561</td>
  <td>2819.888803</td>
  </tr>
</table>

## Convergence

Try completing 4 runs and analyze convergence. A helpful tool is [Tracer](https://github.com/beast-dev/tracer), but BPP provides some helpful summary statistics too. Here, we provide a python script ([scatter-params.py](https://raw.githubusercontent.com/Pas-Kapli/phylophysalia2023/main/third-day/scripts/scatter-params.py)) to help plot posteriors for theta and tau parameters. If we are satisfied, we can use one MCMC analysis from BPP or combine them to report parameter estimates. The plotting script can be executed from the command line with

```bash
# download script
wget https://raw.githubusercontent.com/Pas-Kapli/phylophysalia2023/main/third-day/scripts/scatter-params.py

# run script on your two mcmc files
./scatter-params.py mcmc1.txt mcmc2.txt
```

The script will produce two plots, one for thetas (`thetas.pdf`) and one for taus (`taus.pdf`)

![](https://github.com/Pas-Kapli/phylophysalia2023/blob/main/third-day/fig/thetas-small.png)

The below plot shows a longer run

![](https://github.com/Pas-Kapli/phylophysalia2023/blob/main/third-day/fig/thetas-better.png)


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
  <td>1</td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylophysalia2023/main/third-day/output/out-long/out.long.A00.r1.txt">out.long.A00.r1.txt</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylophysalia2023/main/third-day/output/tgz/A00.long.r1.tar.gz">A00.long.r1.tar.gz</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylophysalia2023/main/third-day/output/out-short/out.short.A00.r1.txt">out.short.A00.r1.txt</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylophysalia2023/main/third-day/output/tgz/A00.short.r1.tar.gz">A00.short.r1.tar.gz</a></td>
</tr>
<tr>
  <td>2</td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylophysalia2023/main/third-day/output/out-long/out.long.A00.r2.txt">out.long.A00.r2.txt</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylophysalia2023/main/third-day/output/tgz/A00.long.r2.tar.gz">A00.long.r2.tar.gz</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylophysalia2023/main/third-day/output/out-short/out.short.A00.r2.txt">out.short.A00.r2.txt</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylophysalia2023/main/third-day/output/tgz/A00.short.r2.tar.gz">A00.short.r2.tar.gz</a></td>
</tr>
<tr>
  <td>3</td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylophysalia2023/main/third-day/output/out-long/out.long.A00.r3.txt">out.long.A00.r3.txt</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylophysalia2023/main/third-day/output/tgz/A00.long.r3.tar.gz">A00.long.r3.tar.gz</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylophysalia2023/main/third-day/output/out-short/out.short.A00.r3.txt">out.short.A00.r3.txt</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylophysalia2023/main/third-day/output/tgz/A00.short.r3.tar.gz">A00.short.r3.tar.gz</a></td>
</tr>
<tr>
  <td>4</td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylophysalia2023/main/third-day/output/out-long/out.long.A00.r4.txt">out.long.A00.r4.txt</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylophysalia2023/main/third-day/output/tgz/A00.long.r4.tar.gz">A00.long.r4.tar.gz</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylophysalia2023/main/third-day/output/out-short/out.short.A00.r4.txt">out.short.A00.r4.txt</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylophysalia2023/main/third-day/output/tgz/A00.short.r4.tar.gz">A00.short.r4.tar.gz</a></td>
</tr>

</table>