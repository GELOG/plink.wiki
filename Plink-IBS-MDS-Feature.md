# Getting started

## IBS-MDS Process

### Process Overview
![PLink IBS-MDS Activity Diagram](http://yuml.me/diagram/nofunky/activity/(start)->[Dataset (text)]->[Dataset' (binary)]->[IBS Matrix], [IBS Matrix]->[IBS Clustering Analysis],[Dataset' (binary)]->[IBS Clustering Analysis]->(end), [IBS Matrix]->[MDS Analysis],[Dataset' (binary)]->[MDS Analysis]->[MDS Plot (Graph)]->(end))

### File Formats Overview
- A _Data set_ in _text mode_ is divided into 2 files: the [`PED`](http://pngu.mgh.harvard.edu/~purcell/plink/data.shtml#ped) file which describe the **genotypes**, and the [`MAP`](http://pngu.mgh.harvard.edu/~purcell/plink/data.shtml#map) file which describes the genetic **variants**.
- A _Data set_ in _binary mode_ is divided into 3 files: the [`BED`](http://pngu.mgh.harvard.edu/~purcell/plink/data.shtml#bed) and `FAM` files which describe the **genotypes**, and the `BIM` file which describes the genetic **variants**.
- An _IBS Matrix_ is stored in a `Genome` file, which generates 1 line for each potential pair of patients. Thus if there is N patients, there will be N! rows. The columns stores some statistical computations.
- An _IBS Clustering Analysis_ generates 4 [cluster files](http://pngu.mgh.harvard.edu/~purcell/plink/data.shtml#clst), hereafter referenced as `Cluster 0`, `Cluster 1`, `Cluster 2`, `Cluster 3`. When constraints are specified, a `HH` file is also created.
- An _MDS Analysis_ generates the same files as an _IBS Clustering Analysis_, but generates a `MDS` file as well.
- The `MDS` file can be plotted into _R Software_ to visualize the data.


## Tutorial

### Datasets
- The _Example dataset_ can be [downloaded here](http://pngu.mgh.harvard.edu/~purcell/plink/dist/example.zip) (15 MB).
- The _HapMap dataset_ can be [downloaded here](http://pngu.mgh.harvard.edu/~purcell/plink/dist/hapmap_r23a.zip) (120 MB).

Start the tutorial with the _Example dataset_ as all operations should complete under 1-2 minutes on a modern laptop. Then, you can go through the tutorial again using the _HapMap dataset_ to understand the scalability issue.


### Generic PLink options
- `--file`:  indicates the prefix of the input files (`.ped`, `.map`).
- `--bfile`: idem, but tells plink to use binary input files instead (`.bed`, `.bim`, `.fam`)
- `--out`:   indicates the prefix of the output files (output format depends on the command being used)
**Note:** You don't need to specify the extensions for any of these files.


### Creating the _binary dataset_ (`--make-bed`)
- **Reference:** http://pngu.mgh.harvard.edu/~purcell/plink/data.shtml#bed
- **Purpose:**  Make binary versions of the PED/MAP files
- **Input:**    `wgas1.ped, wgas1.map`
- **Output:**   `wgas2.bed, wgas2.bim, wgas3.fam`
- **Duration:** 20s

```
plink --file wgas1  --make-bed  --out wgas2
```


### Calculating the _pairwise IBS metrics_ (`--genome`)
- **Reference:** http://pngu.mgh.harvard.edu/~purcell/plink/strat.shtml#cluster
- **Purpose:**  Pre-computes the most expensive step (pairwise IBS metrics) to allow running the cluster analysis multiple times (with different constraints).
- **Input:**    `wgas2.bed, wgas2.bim, wgas3.fam`
- **Output:**   `ibs1.genome`
- **Duration:** 23s   (0.543 MB/sec ; 9943.2 SNP/sec ; 3.913 individuals/sec)

```
plink --bfile wgas2  --genome  --out ibs1
```


### Performing an _IBS clustering analysis_ (`--cluster`)
- **Reference:** http://pngu.mgh.harvard.edu/~purcell/plink/strat.shtml#cluster
- **Purpose:**  Performs a cluster analysis on a pre-computed IBS
- **Input:**    `wgas2.bed, wgas2.bim, wgas3.fam, ibs1.genome`
- **Output:**   `ibs2.cluster0, ibs2.cluster1, ibs2.cluster2, ibs2.cluster3`
- **Duration:** 2s

```
plink --bfile wgas2  --read-genome ibs1.genome  --cluster  --out ibs2
```


### Performing an _IBS clustering analysis_ with one constraint (`--cluster --ppc`)
- **Reference:** http://pngu.mgh.harvard.edu/~purcell/plink/strat.shtml#options
- **Input:**    `wgas2.bed, wgas2.bim, wgas3.fam, ibs1.genome`
- **Output:**   `ibs3.cluster0, ibs3.cluster1, ibs3.cluster2, ibs3.cluster3`
- **Duration:** 2s

```
plink --bfile wgas2  --read-genome ibs1.genome  --cluster  --out ibs3
```


### Performing an _IBS similarity matrix_ (`--cluster --matrix`)
- **Reference:** http://pngu.mgh.harvard.edu/~purcell/plink/strat.shtml#matrix
- **Input:**    `wgas2.bed, wgas2.bim, wgas3.fam, ibs1.genome`
- **Output:**   `ibs4.cluster[0-3], ibs4.mibs`
- **Duration:** 2s

```
plink --bfile wgas2  --read-genome ibs1.genome  --cluster  --matrix  --out ibs4
```


### Performing an _IBS distance matrix_ (`--cluster --matrix`)
- **Reference:** http://pngu.mgh.harvard.edu/~purcell/plink/strat.shtml#matrix
- **Input:**    `wgas2.bed, wgas2.bim, wgas3.fam, ibs1.genome`
- **Output:**   `ibs5.cluster[0-3], ibs5.mdist`
- **Duration:** 2s

```
plink --bfile wgas2  --read-genome ibs1.genome  --cluster  --distance-matrix  --out ibs5
```


### Performing a _MDS analysis_ (`--mds-plot`)
- **Reference:** http://pngu.mgh.harvard.edu/~purcell/plink/strat.shtml#mds
- **Input:**    `hapmap_r23a.{bed,bim,fam}, ibs1.genome`
- **Output:**   `mds1.cluster{0-3}, mds1.hh, mds1.mds`
- **Duration:** 1m 51s

```
plink --bfile hapmap_r23a --read-genome ibs1.genome --cluster --mds-plot 4 --out mds1
```


### Visualizing the _MDS Plot_ (using `R software`)
- **Purpose:**  Generate a plot of the first 2 MDS components, with individuals coloured according to the cluster assignment based on the SNP data. Chinese cluster at the left, Japanese cluster at the right
- **Input:**    `mds1.mds`
- **Output:**   `mds1-strat.png`
- **Duration:**  

```
r -e 'png("mds1-strat.png"); p <- read.table("mds1.mds", header=T); plot( p$C1 , p$C2 , pch=20 , cex=2 , col=p$SOL+1); dev.off();'
```
