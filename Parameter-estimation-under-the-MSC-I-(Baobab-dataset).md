In this demo we will infer the parameters for the MSC-I model with the following topology using the Baobabs dataset.

![](https://github.com/Pas-Kapli/phylophysalia2023/blob/main/figs/baobab-msci.png)

Connect to Amazon cloud with your username and .pem file. Make sure you have changed the permission of the .pem file before connecting.
```bash
chmod 600 file.pem
ssh -i file.pem userX@IP
```
If you are running BPP on **your own PC** please follow the [Installation](Installation) instructions to obtain a BPP binary for your operating system and computer architecture.

We will use the following folder structure:
```
`-- DAY-4
    |-- baobab
    |   |-- A00
    |   |   |-- baobab.A00.ctl
    |   |   `-- baobab.A00.msci.ctl
    |   |-- A01
    |   |   `-- baobab.A01.ctl
    |   |-- baobab.map.txt
    |   `-- baobab.phy
    `-- BPP
        `-- A00
            |-- r1
            |   `-- baobab.A00.msci.ctl
            `-- r2
                `-- baobab.A00.msci.ctl

9 directories, 7 files
```

Below are the steps to create the folder structure, download the data files, and copy control files to the folders where we will run BPP:

```bash
# create folder structure
cd
mkdir -p DAY-4/BPP/A00/r{1,2}

# download and extract data files
cd DAY-4
wget https://github.com/Pas-Kapli/phylophysalia2023/raw/main/data/baobab.tar.gz
tar zxvf baobab.tar.gz
rm baobab.tar.gz

# copy control files to the right folders
cd ~/DAY-4/BPP/A00/
cp ../../baobab/A00/baobab.A00.msci.ctl r1
cp ../../baobab/A00/baobab.A00.msci.ctl r2
```

You can check if your folder structure resembles the one described above using the commands:
```bash
cd ~/DAY-4
tree --charset=ascii
```

## Constructing the newick format for an MSC-I model

To create the newick format for the MSC-I model you can use the BPP `--msci-create` utility. Create a file called `baobab-msci-defs.txt` and use the following specifications to define the MSC-I model:

```
tree (Smic,(Agre,(Adig,(Arub,(Agra,Amad)e)d)c)b)a;
hybridization d Arub, e Amad as y z tau=yes,yes phi=0.1
```

You can create the file with the following commands without the need of using an editor:
```bash
cd ~/DAY-4/BPP/A00
echo 'tree (Smic,(Agre,(Adig,(Arub,(Agra,Amad)e)d)c)b)a;' > baobab-msci-defs.txt
echo 'hybridization d Arub, e Amad as y z tau=yes,yes phi=0.1' >> baobab-msci-defs.txt 
```
and then run the `--msci-create` switch:
```bash
bpp --msci-create baobab-msci-defs.txt
```

You should obtain the following newick string:
```
(Smic, (Agre,(Adig,((z[&phi=0.100000,tau-parent=yes],Arub)y,(Agra,(Amad)z[&phi=0.900000,tau-parent=yes])e)d)c)b)a;
```

We will use the following control file for the inference (which already includes the correct MSC-I model):

```
          seed =  -1

       seqfile = ../../../baobab/baobab.phy
      Imapfile = ../../../baobab/baobab.map.txt
       outfile = model3.out
      mcmcfile = mcmc.txt

 speciesdelimitation = 0
         speciestree = 0

   speciesmodelprior = 1  * 0: uniform LH; 1:uniform rooted trees; 2: uniformSLH; 3: uniformSRooted

  species&tree = 6  Adig Agra Agre Amad Arub Smic
                    3    2    1    2    2    1
                    (Smic, (Agre,(Adig,((z[&phi=0.200000,tau-parent=yes],Arub)y,(Agra,(Amad)z[&phi=0.800000,tau-parent=yes])e)d)c)b)a;
         phase = 0 0 0 0 0 0
                  
        sedata = 1  * 0: no data (prior); 1:seq like
         nloci = 100  * number of data sets in seqfile

     cleandata = 0    * remove sites with ambiguity data (1:yes, 0:no)?

    thetaprior = 2 0.01 e  # invgamma(a, b) for theta
      tauprior = 3 0.07    # invgamma(a, b) for root tau & Dirichlet(a) for other tau's
      phiprior = 1 1

     locusrate = 0
         clock = 1 

      finetune =  1: 0.02 0.02 0.02 0.02 0.02 0.02 0.02 0.02
         print = 1 0 0 0   * MCMC samples, locusrate, heredityscalars, Genetrees
        burnin = 50000
      sampfreq = 2
       nsample = 50000

    #  threads = 4 1 1
```
## Priors

Note that we have the new keyword `phiprior` in the control file, which is used to assign a Beta prior on the parameter $\varphi$ (introgression probability).

The syntax is
```
betaprior = alpha beta
```
where `alpha` and `beta` describe the Beta distribution $Beta(\alpha,\beta)$. Below are some examples of a Beta distribution, and an Inverse Gamma distribution which we used to assign a prior on taus and thetas.

![](https://github.com/Pas-Kapli/phylophysalia2023/blob/main/figs/plot-prior-beta-ig.png)

We typically use `betaprior = 1 1` which is equivalent to a uniform distribution.

## Running BPP

Check that the BPP control files in the `DAY-4/BPP/A00/r1` and `DAY-4/BPP/A00/r2` point to the right PHYLIP (sequence alignment) and map files. They should have the following form:

```
 seqfile = ../../../baobab/baobab.phy
Imapfile = ../../../baobab/baobab.map.txt
```

You can check by:
```bash
cd ~/DAY-4/BPP/A00/
cat r1/baobab.A00.msci.ctl
cat r2/baobab.A00.msci.ctl
```

Finally, run bpp:

```bash
cd ~/DAY-4/BPP/A00/r1
bpp --cfile baobab.A00.msci.ctl
```
If you run into problems with core pinning, or BPP exits with the error: "Error while pinning thread to core." then try running BPP with the `--no-pin` option:

```bash
bpp --no-pin --cfile baobab.A00.msci.ctl
```

Typically, we need to make at least two runs in order to check for convergence. We will compare runs when they finish.

### Synchronization point: Make sure everybody reached this stage
***

The first part of the output is similar to the [output of the A00 run for the MSC model](Parameter-estimation-under-the-MSC-(Baobab-dataset)#output-screen). In addition, it includes a table detailing the node relationships within the species tree, as well as information on nodes participating in hybridization or introgression events.

```
Analysis started at: Mon Nov  6 19:44:02 2023
Using BPP version: 4.7.0
Command: /home3/tomas/GIT/bpp/src/bpp --cfile baobab.A00.msci.ctl 

Seed: 1740659697 (randomly generated)
Species tree contains hybridization/introgression events.

Hybridization events: 1
Bidirectional introgressions: 0
Label        Node  Child1  Child2  Parent
Adig            0     N/A     N/A       8
Agra            1     N/A     N/A      11
Agre            2     N/A     N/A       7
Amad            3     N/A     N/A      12
Arub            4     N/A     N/A      10
Smic            5     N/A     N/A       6
a               6       5       7     N/A
b               7       2       8       6
c               8       0       9       7
d               9      10      11       8
y              10      13       4       9
e              11       1      12       9
z              12       3     N/A      11   [tau = 1, phi = 0.800000, prop_tau = 1, has_phi = 1]  phi_z : e -> z
z              13     N/A     N/A      10   Mirrored hybridization node [Hybrid = z (12)]   [tau = 1, phi = 0.200000, prop_tau = 0, has_phi = 0]


 Locus | Model | Sequences | Length | Ambiguous sites | Compressed | Base freqs 
-------+-------+-----------+--------+-----------------+------------+------------
     1 |  JC69 |        10 |    960 |              12 |         19 |      Fixed 
     2 |  JC69 |        10 |    933 |              72 |         18 |      Fixed 
.
.
.
```

The last two lines of the table:
```
z              12       3     N/A      11   [tau = 1, phi = 0.800000, prop_tau = 1, has_phi = 1]  phi_z : e -> z
z              13     N/A     N/A      10   Mirrored hybridization node [Hybrid = z (12)]   [tau = 1, phi = 0.200000, prop_tau = 0, has_phi = 0]
```
indicate that node `z` is a so-called "hybridization" node, and has two parents (hence listed twice), node e and y with indices 11 and 10.
Furthermore, it defines the parameter `phi_z : e -> z` ($\varphi_z$) as the proportion of genetic information in **z** originating from ancestor **e**.

The next part provides a description of the values printed on screen during the MCMC run. BPP prints many values on screen which we can cluster into three categories:

* The first column is a progress indicator with the percentage of the the completed MCMC run. Negative progress means we are still in the burn-in.
* The next block of columns shows the acceptance proportions for each activated MCMC move. In our case we have seven active proposals.
* The remaining columns indicate information about the chain at that point in the run. Those are running means for three thetas and three taus, the phi parameter, the sum of gene tree log-densities, and the mean log-likelihood.

Since finetune was set to 1, BPP optimizes step-length values during burn-in, such that acceptance proportions (Pjump) are around 30%.

BPP typically does four rounds of optimization and prints on screen the Current Pjump (acceptance proportions for each enabled MCMC move at that step), Current finetune (step-length/tuning parameters at that step) and New finetune (the new optimized tuning parameter values).

```
-*- Terms index -*-

  Prgs: progress of MCMC run (negative progress means burnin)
  Gage: gene-tree age proposal
  Gspr: gene-tree SPR proposal
   th1: species tree theta proposal  (sliding window)
   thg: species tree theta proposal  (gibbs sampler)
   tau: species tree tau proposal
   mix: mixing proposal
   phi: MSCi phi parameter proposal
theta1: mean theta of node 1
theta2: mean theta of node 2
theta3: mean theta of node 4
  tau1: mean tau of node 6
  tau2: mean tau of node 7
  tau3: mean tau of node 8
  phi1: mean of phi_z : e -> z
log-PG: log-probability of gene trees (MSCi)
 log-L: mean log-L of observing data

     |       Acceptance proportions       |
Prgs | Gage Gspr  th1  thg  tau  mix  phi | theta1 theta2 theta3    tau1   tau2   tau3    phi1       log-PG          log-L
--------------------------------------------------------------------------------------------------------------------------
 -15%  0.33 0.03 0.17 1.00 0.09 0.24 0.73   0.0060 0.0052 0.0058  0.0114 0.0051 0.0049  0.6152   3488.90330  -451081.14132  1:36

                      Gage    Gspr     th1     tau     mix lrht     phi   pi qmat alfa mubr nubr mu_i nu_i brte mrte mr_i
Current Pjump:     0.33219 0.03283 0.17128 0.08761 0.24140   -  0.72824   -    -    -    -    -    -    -    -  - - 
Current finetune:  0.02000 0.02000 0.02000 0.02000 0.02000   -  0.02000   -    -    -    -    -    -    -    -  - - 
New finetune:      0.02257 0.00203 0.01082 0.00544 0.01564   -  0.08630   -    -    -    -    -    -    -    -  - - 

 -10%  0.33 0.28 0.24 1.00 0.09 0.34 0.28   0.0059 0.0053 0.0045  0.0128 0.0050 0.0049  0.7913   3514.25106  -451079.25169  3:09

                      Gage    Gspr     th1     tau     mix lrht     phi   pi qmat alfa mubr nubr mu_i nu_i brte mrte mr_i
Current Pjump:     0.33106 0.27835 0.23809 0.09497 0.34304   -  0.27924   -    -    -    -    -    -    -    -  - - 
Current finetune:  0.02257 0.00203 0.01082 0.00544 0.01564   -  0.08630   -    -    -    -    -    -    -    -  - - 
New finetune:      0.02536 0.00186 0.00834 0.00160 0.01835   -  0.07945   -    -    -    -    -    -    -    -  - - 

  -5%  0.33 0.29 0.22 1.00 0.09 0.27 0.37   0.0059 0.0054 0.0042  0.0128 0.0049 0.0048  0.6972   3530.20998  -451076.02058  4:41

                      Gage    Gspr     th1     tau     mix lrht     phi   pi qmat alfa mubr nubr mu_i nu_i brte mrte mr_i
Current Pjump:     0.33236 0.29368 0.21908 0.09359 0.27448   -  0.36932   -    -    -    -    -    -    -    -  - - 
Current finetune:  0.02536 0.00186 0.00834 0.00160 0.01835   -  0.07945   -    -    -    -    -    -    -    -  - - 
New finetune:      0.02864 0.00181 0.00586 0.00047 0.01657   -  0.10219   -    -    -    -    -    -    -    -  - - 

   0%  0.33 0.30 0.28 1.00 0.11 0.32 0.25   0.0058 0.0053 0.0044  0.0127 0.0049 0.0048  0.7393   3539.09995  -451075.53289  6:14

                      Gage    Gspr     th1     tau     mix lrht     phi   pi qmat alfa mubr nubr mu_i nu_i brte mrte mr_i
Current Pjump:     0.33020 0.29756 0.28169 0.11134 0.32016   -  0.25404   -    -    -    -    -    -    -    -  - - 
Current finetune:  0.02864 0.00181 0.00586 0.00047 0.01657   -  0.10219   -    -    -    -    -    -    -    -  - - 
New finetune:      0.03208 0.00180 0.00545 0.00016 0.01789   -  0.08457   -    -    -    -    -    -    -    -  - - 

   5%  0.33 0.30 0.30 1.00 0.31 0.29 0.32   0.0059 0.0053 0.0046  0.0129 0.0049 0.0048  0.7542   3486.84327  -451077.55639  7:45
  10%  0.33 0.30 0.30 1.00 0.31 0.29 0.32   0.0059 0.0054 0.0045  0.0129 0.0049 0.0048  0.7511   3564.01626  -451078.02889  9:16
  15%  0.33 0.30 0.30 1.00 0.31 0.29 0.31   0.0060 0.0054 0.0045  0.0130 0.0049 0.0048  0.7548   3517.70990  -451078.44984  10:47
  20%  0.33 0.30 0.30 1.00 0.31 0.29 0.31   0.0060 0.0054 0.0046  0.0129 0.0049 0.0048  0.7557   3490.34447  -451077.35747  12:18
  25%  0.33 0.30 0.30 1.00 0.31 0.29 0.31   0.0059 0.0054 0.0046  0.0129 0.0049 0.0048  0.7509   3602.72813  -451077.43202  13:50
  30%  0.33 0.30 0.30 1.00 0.31 0.29 0.31   0.0059 0.0054 0.0046  0.0129 0.0049 0.0048  0.7350   3432.03562  -451077.14178  15:22
  35%  0.33 0.30 0.30 1.00 0.31 0.29 0.31   0.0059 0.0053 0.0046  0.0129 0.0049 0.0048  0.7408   3561.99814  -451077.29796  16:54
  40%  0.33 0.30 0.30 1.00 0.31 0.29 0.31   0.0059 0.0053 0.0046  0.0129 0.0049 0.0048  0.7412   3477.84331  -451077.64278  18:24
  45%  0.33 0.30 0.31 1.00 0.31 0.29 0.31   0.0059 0.0053 0.0046  0.0129 0.0049 0.0048  0.7419   3486.80273  -451077.69558  19:54
  50%  0.33 0.30 0.31 1.00 0.31 0.29 0.31   0.0059 0.0053 0.0045  0.0129 0.0049 0.0048  0.7388   3490.16155  -451077.61576  21:24
  55%  0.33 0.30 0.31 1.00 0.31 0.29 0.32   0.0059 0.0053 0.0045  0.0129 0.0049 0.0048  0.7373   3561.85026  -451077.55938  22:53
  60%  0.33 0.30 0.31 1.00 0.31 0.29 0.32   0.0059 0.0053 0.0045  0.0129 0.0049 0.0048  0.7380   3471.39068  -451077.57292  24:22
  65%  0.33 0.30 0.31 1.00 0.31 0.29 0.31   0.0059 0.0053 0.0046  0.0129 0.0049 0.0048  0.7419   3567.61622  -451077.57735  25:52
  70%  0.33 0.30 0.31 1.00 0.31 0.29 0.31   0.0059 0.0053 0.0045  0.0129 0.0049 0.0048  0.7415   3512.21047  -451077.57208  27:22
  75%  0.33 0.30 0.31 1.00 0.31 0.29 0.32   0.0059 0.0053 0.0045  0.0129 0.0049 0.0048  0.7406   3530.11977  -451077.47915  28:51
  80%  0.33 0.30 0.31 1.00 0.31 0.29 0.32   0.0059 0.0053 0.0045  0.0129 0.0049 0.0048  0.7408   3537.81319  -451077.57156  30:21
  85%  0.33 0.30 0.31 1.00 0.31 0.29 0.32   0.0059 0.0053 0.0045  0.0129 0.0049 0.0048  0.7423   3496.64198  -451077.52301  31:50
  90%  0.33 0.30 0.31 1.00 0.30 0.29 0.32   0.0059 0.0053 0.0045  0.0129 0.0049 0.0048  0.7419   3516.19002  -451077.51560  33:20
  95%  0.33 0.30 0.31 1.00 0.30 0.29 0.32   0.0059 0.0053 0.0045  0.0129 0.0049 0.0048  0.7427   3511.66455  -451077.49108  34:50
 100%  0.33 0.30 0.31 1.00 0.30 0.29 0.32   0.0059 0.0053 0.0045  0.0129 0.0049 0.0048  0.7432   3475.75176  -451077.54794  36:19

36:19 spent in MCMC
```

The last part provides a summary:

```
          theta_1Adig	theta_2Agra	theta_4Amad	theta_5Arub	theta_7a	theta_8b	theta_9c	theta_10d	theta_11y	theta_12e	theta_13z	theta_14z	tau_7a	tau_8b	tau_9c	tau_10d	tau_11y	tau_12e	tau_13z	phi_z<-e	lnL
mean      0.005901  0.005319  0.004523  0.006594  0.035868  0.022982  0.013351  0.009927  0.006740  0.008832  0.005496  0.008985  0.012926  0.004893  0.004785  0.004221  0.002786  0.003595  0.002232  0.743170  -451077.509727
median    0.005851  0.005279  0.004328  0.006481  0.035736  0.022911  0.008452  0.009189  0.006145  0.007603  0.003840  0.005517  0.012921  0.004891  0.004786  0.004238  0.002802  0.003614  0.002352  0.775139  -451077.224500
S.D       0.000690  0.000659  0.001065  0.001055  0.002996  0.001663  0.028873  0.004921  0.003022  0.005467  0.005984  0.012242  0.000685  0.000175  0.000171  0.000247  0.000364  0.000290  0.000580  0.153389  24.250948
min       0.003571  0.003168  0.002365  0.003797  0.025287  0.016760  0.000885  0.001221  0.000977  0.001050  0.000597  0.000665  0.010623  0.004221  0.003926  0.003128  0.000879  0.001053  0.000063  0.000148  -451188.139000
max       0.009963  0.008940  0.026619  0.023849  0.051361  0.031126  1.268943  0.050648  0.078205  0.097548  0.129229  0.178624  0.015604  0.005636  0.005506  0.005020  0.004122  0.004470  0.003749  0.998410  -450982.647000
2.5%      0.004716  0.004191  0.003333  0.004925  0.030365  0.019903  0.002362  0.002814  0.003118  0.002427  0.001593  0.001695  0.011594  0.004558  0.004444  0.003698  0.001997  0.003031  0.000872  0.336098  -451125.842000
97.5%     0.007402  0.006751  0.007134  0.008960  0.042100  0.026392  0.046387  0.021432  0.013791  0.022755  0.020303  0.038209  0.014271  0.005241  0.005117  0.004657  0.003459  0.004077  0.003106  0.942788  -451030.871000
2.5%HPD   0.004635  0.004092  0.003059  0.004715  0.030049  0.019688  0.001263  0.001966  0.002507  0.001533  0.001012  0.000912  0.011589  0.004556  0.004445  0.003727  0.002069  0.003064  0.000896  0.440232  -451124.969000
97.5%HPD  0.007282  0.006612  0.006338  0.008594  0.041708  0.026150  0.033856  0.019306  0.012241  0.019044  0.014386  0.026320  0.014263  0.005238  0.005117  0.004679  0.003512  0.004099  0.003123  0.977787  -451030.092000
ESS*      3454.820264  3024.491307  650.113662  1390.957979  1889.695076  3329.279223  345.963047  2067.936068  2566.286541  3893.733204  1282.636968  561.857678  320.094242  1024.106537  1510.041573  1314.864387  469.785603  1031.311713  368.474576  500.430844  6146.138186
Eff*      0.034548  0.030245  0.006501  0.013910  0.018897  0.033293  0.003460  0.020679  0.025663  0.038937  0.012826  0.005619  0.003201  0.010241  0.015100  0.013149  0.004698  0.010313  0.003685  0.005004  0.061461
List of nodes, taus and thetas:
Node (+1)       Tau      Theta    Label
0          0.000000   0.005901    Adig
1          0.000000   0.005319    Agra
2          0.000000  -1.000000    Agre
3          0.000000   0.004523    Amad
4          0.000000   0.006594    Arub
5          0.000000  -1.000000    Smic
6          0.012926   0.035868    a
7          0.004893   0.022982    b
8          0.004785   0.013351    c
9          0.004221   0.009927    d
10         0.002786   0.006740    y
11         0.003595   0.008832    e
12         0.002232   0.005496    z
13         0.002232   0.008985    z

Species tree network:
(Smic, (Agre,(Adig,((z[&phi=0.256830,tau-parent=yes],Arub)y,(Agra,(Amad)z[&phi=0.743170,tau-parent=yes])e)d)c)b)a;

Species tree network with attributes (thetas and tau 95% HPD), and branch lengths (tau difference):
(Smic: 0.012926, (Agre: 0.004893, (Adig: 0.004785, ((z: 0.000554, Arub: 0.002786)y[&height_95%_HPD={0.00206900, 0.00351200}, theta=0.0067397]: 0.001435, (Agra: 0.003595, (Amad: 0.002232)z[&height_95%_HPD={0.00089600, 0.00312300}, theta=0.0054963]: 0.001363)e[&height_95%_HPD={0.00306400, 0.00409900}, theta=0.0088315]: 0.000626)d[&height_95%_HPD={0.00372700, 0.00467900}, theta=0.0099266]: 0.000563)c[&height_95%_HPD={0.00444500, 0.00511700}, theta=0.0133506]: 0.000109)b[&height_95%_HPD={0.00455600, 0.00523800}, theta=0.0229821]: 0.008033)a[&height_95%_HPD={0.01158900, 0.01426300}, theta=0.0358679];

Species tree network with taus and thetas:
(Smic , (Agre , (Adig #0.005901, ((z[&phi=0.256830,tau-parent=yes]:0.002232 #0.008985, Arub #0.006594)y:0.002786 #0.006740, (Agra #0.005319, (Amad #0.004523)z[&phi=0.743170,tau-parent=yes]:0.002232 #0.005496)e:0.003595 #0.008832)d:0.004221 #0.009927)c:0.004785 #0.013351)b:0.004893 #0.022982)a:0.012926 #0.035868;
```
<table>
<tr>
  <td>&nbsp;</td>
  <td><b>theta_1Adig</b></td>
  <td><b>theta_2Agra</b></td>
  <td><b>theta_4Amad</b></td>
  <td><b>theta_5Arub</b></td>
  <td><b>theta_7a</b></td>
  <td><b>theta_8b</b></td>
  <td><b>theta_9c</b></td>
  <td><b>theta_10d</b></td>
  <td><b>theta_11y</b></td>
  <td><b>theta_12e</b></td>
  <td><b>theta_13z</b></td>
  <td><b>theta_14z</b></td>
  <td><b>tau_7a</b></td>
  <td><b>tau_8b</b></td>
  <td><b>tau_9c</b></td>
  <td><b>tau_10d</b></td>
  <td><b>tau_11y</b></td>
  <td><b>tau_12e</b></td>
  <td><b>tau_13z</b></td>
  <td><b>phi_z<-e</b></td>
</tr>
<tr>
  <td><b>mean</b></td>
  <td>0.005901</td>
  <td>0.005319</td>
  <td>0.004523</td>
  <td>0.006594</td>
  <td>0.035868</td>
  <td>0.022982</td>
  <td>0.013351</td>
  <td>0.009927</td>
  <td>0.006740</td>
  <td>0.008832</td>
  <td>0.005496</td>
  <td>0.008985</td>
  <td>0.012926</td>
  <td>0.004893</td>
  <td>0.004785</td>
  <td>0.004221</td>
  <td>0.002786</td>
  <td>0.003595</td>
  <td>0.002232</td>
  <td>0.743170</td>
</tr>
<tr>
  <td><b>median</b></td>
  <td>0.005851</td>
  <td>0.005279</td>
  <td>0.004328</td>
  <td>0.006481</td>
  <td>0.035736</td>
  <td>0.022911</td>
  <td>0.008452</td>
  <td>0.009189</td>
  <td>0.006145</td>
  <td>0.007603</td>
  <td>0.003840</td>
  <td>0.005517</td>
  <td>0.012921</td>
  <td>0.004891</td>
  <td>0.004786</td>
  <td>0.004238</td>
  <td>0.002802</td>
  <td>0.003614</td>
  <td>0.002352</td>
  <td>0.775139</td>
</tr>
<tr>
  <td><b>S.D</b></td>
  <td>0.000690</td>
  <td>0.000659</td>
  <td>0.001065</td>
  <td>0.001055</td>
  <td>0.002996</td>
  <td>0.001663</td>
  <td>0.028873</td>
  <td>0.004921</td>
  <td>0.003022</td>
  <td>0.005467</td>
  <td>0.005984</td>
  <td>0.012242</td>
  <td>0.000685</td>
  <td>0.000175</td>
  <td>0.000171</td>
  <td>0.000247</td>
  <td>0.000364</td>
  <td>0.000290</td>
  <td>0.000580</td>
  <td>0.153389</td>
</tr>
<tr>
  <td><b>min</b></td>
  <td>0.003571</td>
  <td>0.003168</td>
  <td>0.002365</td>
  <td>0.003797</td>
  <td>0.025287</td>
  <td>0.016760</td>
  <td>0.000885</td>
  <td>0.001221</td>
  <td>0.000977</td>
  <td>0.001050</td>
  <td>0.000597</td>
  <td>0.000665</td>
  <td>0.010623</td>
  <td>0.004221</td>
  <td>0.003926</td>
  <td>0.003128</td>
  <td>0.000879</td>
  <td>0.001053</td>
  <td>0.000063</td>
  <td>0.000148</td>
</tr>
<tr>
  <td><b>max</b></td>
  <td>0.009963</td>
  <td>0.008940</td>
  <td>0.026619</td>
  <td>0.023849</td>
  <td>0.051361</td>
  <td>0.031126</td>
  <td>1.268943</td>
  <td>0.050648</td>
  <td>0.078205</td>
  <td>0.097548</td>
  <td>0.129229</td>
  <td>0.178624</td>
  <td>0.015604</td>
  <td>0.005636</td>
  <td>0.005506</td>
  <td>0.005020</td>
  <td>0.004122</td>
  <td>0.004470</td>
  <td>0.003749</td>
  <td>0.998410</td>
</tr>
<tr>
  <td><b>2.5%</b></td>
  <td>0.004716</td>
  <td>0.004191</td>
  <td>0.003333</td>
  <td>0.004925</td>
  <td>0.030365</td>
  <td>0.019903</td>
  <td>0.002362</td>
  <td>0.002814</td>
  <td>0.003118</td>
  <td>0.002427</td>
  <td>0.001593</td>
  <td>0.001695</td>
  <td>0.011594</td>
  <td>0.004558</td>
  <td>0.004444</td>
  <td>0.003698</td>
  <td>0.001997</td>
  <td>0.003031</td>
  <td>0.000872</td>
  <td>0.336098</td>
</tr>
<tr>
  <td><b>97.5%</b></td>
  <td>0.007402</td>
  <td>0.006751</td>
  <td>0.007134</td>
  <td>0.008960</td>
  <td>0.042100</td>
  <td>0.026392</td>
  <td>0.046387</td>
  <td>0.021432</td>
  <td>0.013791</td>
  <td>0.022755</td>
  <td>0.020303</td>
  <td>0.038209</td>
  <td>0.014271</td>
  <td>0.005241</td>
  <td>0.005117</td>
  <td>0.004657</td>
  <td>0.003459</td>
  <td>0.004077</td>
  <td>0.003106</td>
  <td>0.942788</td>
</tr>
<tr>
  <td><b>2.5%HPD</b></td>
  <td>0.004635</td>
  <td>0.004092</td>
  <td>0.003059</td>
  <td>0.004715</td>
  <td>0.030049</td>
  <td>0.019688</td>
  <td>0.001263</td>
  <td>0.001966</td>
  <td>0.002507</td>
  <td>0.001533</td>
  <td>0.001012</td>
  <td>0.000912</td>
  <td>0.011589</td>
  <td>0.004556</td>
  <td>0.004445</td>
  <td>0.003727</td>
  <td>0.002069</td>
  <td>0.003064</td>
  <td>0.000896</td>
  <td>0.440232</td>
</tr>
<tr>
  <td><b>97.5%HPD</b></td>
  <td>0.007282</td>
  <td>0.006612</td>
  <td>0.006338</td>
  <td>0.008594</td>
  <td>0.041708</td>
  <td>0.026150</td>
  <td>0.033856</td>
  <td>0.019306</td>
  <td>0.012241</td>
  <td>0.019044</td>
  <td>0.014386</td>
  <td>0.026320</td>
  <td>0.014263</td>
  <td>0.005238</td>
  <td>0.005117</td>
  <td>0.004679</td>
  <td>0.003512</td>
  <td>0.004099</td>
  <td>0.003123</td>
  <td>0.977787</td>
</tr>
<tr>
  <td><b>ESS</b></td>
  <td>0.007282</td>
  <td>0.006612</td>
  <td>0.006338</td>
  <td>0.008594</td>
  <td>0.041708</td>
  <td>0.026150</td>
  <td>0.033856</td>
  <td>0.019306</td>
  <td>0.012241</td>
  <td>0.019044</td>
  <td>0.014386</td>
  <td>0.026320</td>
  <td>0.014263</td>
  <td>0.005238</td>
  <td>0.005117</td>
  <td>0.004679</td>
  <td>0.003512</td>
  <td>0.004099</td>
  <td>0.003123</td>
  <td>0.977787</td>
</tr>
</table>

![](https://github.com/Pas-Kapli/phylophysalia2023/blob/main/figs/baobab-msci-final.png)

## Convergence

Try completing 2 runs and analyze convergence. A helpful tool is [Tracer](https://github.com/beast-dev/tracer), but BPP provides some helpful summary statistics too. Here, we provide a python script ([scatter-params.py](https://raw.githubusercontent.com/Pas-Kapli/phylophysalia2023/main/third-day/scripts/scatter-params.py)) to help plot posteriors for theta and tau parameters. If we are satisfied, we can use one MCMC analysis from BPP or combine them to report parameter estimates. The plotting script can be executed from the command line with

```bash
# download script
wget https://raw.githubusercontent.com/Pas-Kapli/phylophysalia2023/main/third-day/scripts/scatter-params.py

# run script on your two mcmc files
./scatter-params.py mcmc1.txt mcmc2.txt
```

The script will produce three plots, one for thetas (`thetas.pdf`), one for taus (`taus.pdf`) and one for phis (`phis.pdf`).

![](https://github.com/Pas-Kapli/phylophysalia2023/blob/main/fourth-day/output/thetas-short.png)

The below plot shows a longer run

![](https://github.com/Pas-Kapli/phylophysalia2023/blob/main/fourth-day/output/thetas-long.png)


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
  <td>1</td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylophysalia2023/main/fourth-day/output/out-long/out.long.A00.msci.r1.txt">out.long.A00.msci.r1.txt</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylophysalia2023/main/fourth-day/output/tgz/MSCI-long-r1.tar.gz">MSCI-long.r1.tar.gz</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylophysalia2023/main/fourth-day/output/out-short/out.short.A00.msci.r1.txt">out.short.A00.msci.r1.txt</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylophysalia2023/main/fourth-day/output/tgz/MSCI-short-r1.tar.gz">MSCI-short-r1.tar.gz</a></td>
</tr>
<tr>
  <td>2</td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylophysalia2023/main/fourth-day/output/out-long/out.long.A00.msci.r2.txt">out.long.A00.msci.r2.txt</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylophysalia2023/main/fourth-day/output/tgz/MSCI-long-r2.tar.gz">MSCI-long-r2.tar.gz</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylophysalia2023/main/fourth-day/output/out-short/out.short.A00.msci.r2.txt">out.short.msci.A00.r2.txt</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylophysalia2023/main/fourth-day/output/tgz/MSCI-short-r2.tar.gz">MSCI-short-r2.tar.gz</a></td>
</tr>

</table>

### Additional options

See the theta models regarding population size parameters. See page 28 of the [BPP manual](https://github.com/bpp/bpp/blob/master/bpp4DOC.pdf)

#### Next: [Optional: Hypothesis testing with BPP](Hypothesis-testing-with-BPP)