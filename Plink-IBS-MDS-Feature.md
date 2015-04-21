# Getting started

## IBS-MDS Process

### Process Overview
![PLink IBS-MDS Activity Diagram](http://yuml.me/diagram/plain;dir:LR/activity/%28start%29->[Dataset %28text%29]->[Dataset' %28binary%29]->[Pairwise IBS Metrics], [Pairwise IBS Metrics]->[IBS Clustering Analysis],[Dataset' %28binary%29]->[IBS Clustering Analysis]->%28end%29, [Pairwise IBS Metrics]->[MDS Analysis],[Dataset' %28binary%29]->[MDS Analysis]->[MDS Plot %28Graph%29]->%28end%29)



### File Formats Overview
- A _Data set_ in _text mode_ is divided into 2 files: the [`PED`](http://pngu.mgh.harvard.edu/~purcell/plink/data.shtml#ped) file which describe the **genotypes**, and the [`MAP`](http://pngu.mgh.harvard.edu/~purcell/plink/data.shtml#map) file which describes the genetic **variants**.
- A _Data set_ in _binary mode_ is divided into 3 files: the [`BED`](http://pngu.mgh.harvard.edu/~purcell/plink/data.shtml#bed) and `FAM` files which describe the **genotypes**, and the `BIM` file which describes the genetic **variants**.
- An _IBS Matrix_ is stored in a `Genome` file, which generates 1 line for each potential pair of patients. Thus if there is N patients, there will be N! rows. The columns stores some statistical computations.
- An _IBS Clustering Analysis_ generates 4 [cluster files](http://pngu.mgh.harvard.edu/~purcell/plink/data.shtml#clst), hereafter referenced as `Cluster 0`, `Cluster 1`, `Cluster 2`, `Cluster 3`. When constraints are specified, a `HH` file is also created.
- An _MDS Analysis_ generates the same files as an _IBS Clustering Analysis_, but generates a `MDS` file as well.
- The `MDS` file can be plotted into _R Software_ to visualize the data.


### File Formats Class Diagrams
![Text Dataset Class Diagram](http://yuml.me/diagram/plain;dir:LR/class/[PED Record|FID: Family ID;IID: Individual ID;Paternal ID;Maternal ID;Sex;Phenotype;Genotype 1 Allele 1;Genotype 1 Allele 2;...;Genotype 1 Allele N;Genotype 1 Allele N],   [MAP Record|Chromosome;Variant Identifier;Genetic Distance;Base-pair position],   [PED Record] *-* [MAP Record])

![Binary Dataset Class Diagram](http://yuml.me/diagram/plain;dir:LR/class/[FAM Record|FID: Family ID;IID: Individual ID;Paternal ID;Maternal ID;Sex;Phenotype],   [BED Record|IID: Individual ID;Variant Identifier;Genotype Allele 1;Genotype Allele 2],   [BIM Record|Chromosome;Variant Identifier;Genetic Distance;Base-pair position;Reference allele;Alternate allele],   [FAM Record] 1-* [BED Record], [BED Record] *-1 [BIM Record])


![Pairwise IBS Metrics Class Diagram](http://yuml.me/diagram/plain;dir:LR/class/[Genome Record|FID1: Family ID of individual 1;IID1: Individual ID of individual 1;FID2: Family ID of individual 2;IID2: Individual ID of individual 2;RT: Relationship type given PED file;EZ: Expected IBD sharing given PED file;Z0: P%28IBD=0%29; Z1: P%28IBD=1%29; Z2: P%28IBD=2%29; PI_HAT: Proportion IBD; PHE: Pairwise phenotypic code; DST: IBS distance; PPC: IBS binomial test; RATIO: of HetHet; IBS0; IBS1; IBS2; HOMHOM; HETHET])

![Cluster Class Diagram](http://yuml.me/diagram/plain;dir:LR/class/[Cluster 0], [Cluster 1], [Cluster 2], [Cluster 3])




## Tutorial

### Datasets
- The _Example dataset_ can be [downloaded here](http://pngu.mgh.harvard.edu/~purcell/plink/dist/example.zip) (15 MB). Contains 90 individuals and 230,000 variants.
- The _HapMap (phase II) dataset_ can be [downloaded here](http://pngu.mgh.harvard.edu/~purcell/plink/dist/hapmap_r23a.zip) (120 MB). Contains 270 individuals and 4M variants.
- The _HapMap (phase III) dataset_ can be downloaded here: [MAP file](ftp://ftp.ncbi.nlm.nih.gov/hapmap/genotypes/2009-01_phaseIII/plink_format/hapmap3_r2_b36_fwd.consensus.qc.poly.map.bz2) (12 MB), [PED file](ftp://ftp.ncbi.nlm.nih.gov/hapmap/genotypes/2009-01_phaseIII/plink_format/hapmap3_r2_b36_fwd.consensus.qc.poly.ped.bz2) (850 MB). Contains 1184 individuals and 1.4M variants.

Start the tutorial with the _Example dataset_ as all operations should complete under 1-2 minutes on a modern laptop.

Then, you can go through the tutorial again using the _HapMap dataset_ to understand the scalability issue. To simplify the process and use the same commands with both datasets, you can symlink the files to match the first dataset (_be sure to use a distinct folder though_), as follows:

```bash
ln -s hapmap_r23a.bed wgas2.bed
ln -s hapmap_r23a.bim wgas2.bim
ln -s hapmap_r23a.fam wgas2.fam
```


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
- **Duration:** 22s

_(Time is benchmarked using the `time` UNIX command)_

**Note:** Skip this step when using the second dataset.
```
plink --file wgas1  --make-bed  --out wgas2
```


### Calculating the _pairwise IBS metrics_ (`--genome`)
- **Reference:** http://pngu.mgh.harvard.edu/~purcell/plink/strat.shtml#cluster
- **Purpose:**  Pre-computes the most expensive step (pairwise IBS metrics) to allow running the cluster analysis multiple times (with different constraints).
- **Input:**    `wgas2.bed, wgas2.bim, wgas3.fam`
- **Output:**   `ibs1.genome`
- **Duration:** 25s (example) , 1h05m46s (hapmap\_r23a)

```
plink --bfile wgas2  --genome  --out ibs1
```


### Performing an _IBS clustering analysis_ (`--cluster`)
- **Reference:** http://pngu.mgh.harvard.edu/~purcell/plink/strat.shtml#cluster
- **Purpose:**  Performs a cluster analysis on a pre-computed IBS
- **Input:**    `wgas2.bed, wgas2.bim, wgas3.fam, ibs1.genome`
- **Output:**   `ibs2.cluster[0-3], ibs2.hh`
- **Duration:** 3s (example) , 2m12s (hapmap\_r23a)

```
plink --bfile wgas2  --read-genome ibs1.genome  --out ibs2 \
      --cluster
```


### Performing an _IBS clustering analysis_ with two constraints (`--cluster --ppc --cc`)
- **Reference:** http://pngu.mgh.harvard.edu/~purcell/plink/strat.shtml#options
- **Input:**    `wgas2.bed, wgas2.bim, wgas3.fam, ibs1.genome`
- **Output:**   `ibs3.cluster[0-3], ibs3.hh`
- **Duration:** 3s (example) , 2m09s (hapmap\_r23a)

```
plink --bfile wgas2  --read-genome ibs1.genome --out ibs3 \
      --cluster --ppc 0.01 --cc
```


### Performing an _IBS similarity matrix_ (`--cluster --matrix`)
- **Reference:** http://pngu.mgh.harvard.edu/~purcell/plink/strat.shtml#matrix
- **Input:**    `wgas2.bed, wgas2.bim, wgas3.fam, ibs1.genome`
- **Output:**   `ibs4.cluster[0-3], ibs4.hh, ibs4.mibs`
- **Duration:** 3s (example) , 2m09s (hapmap\_r23a)

```
plink --bfile wgas2  --read-genome ibs1.genome  --out ibs4 \
      --cluster  --matrix
```


### Performing an _IBS distance matrix_ (`--cluster --distance-matrix`)
- **Reference:** http://pngu.mgh.harvard.edu/~purcell/plink/strat.shtml#matrix
- **Input:**    `wgas2.bed, wgas2.bim, wgas3.fam, ibs1.genome`
- **Output:**   `ibs5.cluster[0-3], ibs5.hh, ibs5.mdist`
- **Duration:** 3s (example) , 2m12s (hapmap\_r23a)

```
plink --bfile wgas2  --read-genome ibs1.genome --out ibs5 \
      --cluster  --distance-matrix
```


### Performing a _MDS analysis_ (`--mds-plot`)
- **Reference:** http://pngu.mgh.harvard.edu/~purcell/plink/strat.shtml#mds
- **Input:**    `hapmap_r23a.{bed,bim,fam}, ibs1.genome`
- **Output:**   `mds1.cluster{0-3}, mds1.hh, mds1.mds`
- **Duration:** 3s (example) , 2m09s (hapmap\_r23a)

```
plink --bfile wgas2  --read-genome ibs1.genome  --out mds1 \
      --cluster  --mds-plot 4
```


### Visualizing the _MDS Plot_ (using `R software`)
- **Purpose:**  Generate a plot of the first 2 MDS components, with individuals coloured according to the cluster assignment based on the SNP data. Chinese cluster at the left, Japanese cluster at the right
- **Input:**    `mds1.mds`
- **Output:**   `mds1-strat.png`
- **Duration:** 1s

```
r -e 'png("mds1-strat.png"); p <- read.table("mds1.mds", header=T); plot( p$C1 , p$C2 , pch=20 , cex=2 , col=p$SOL+1); dev.off();'
```


### Finding outliers
TODO

## Duration with Plink2
It turns out Plink2 (still in beta) is much faster. What was taking 1 hour now takes under 10 seconds using 8 threads.

