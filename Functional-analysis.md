# Common downstream analyses

## Genomic signal heatmaps and aggregate plots using [deepTools](https://deeptools.readthedocs.io/en/develop/)

### Use on hpf:

```bash
module load python/3.6.7_deepTools
```

### Input signal tracks

BigWig files can be generated from:
- deepTools bamCoverage
- bedGraphs by MACS

###  Use tools [computeMatrix](https://deeptools.readthedocs.io/en/develop/content/tools/computeMatrix.html) and [plotHeatmap](https://deeptools.readthedocs.io/en/develop/content/tools/plotHeatmap.html) or [plotProfile](https://deeptools.readthedocs.io/en/develop/content/tools/plotProfile.html)

Example1: plot chipseq signal across genebodies 

- generate a gtf/bed file of genes of interest

For example, subset a full gtf file for only lines annotating genes to avoid multiple TSSs being considered for each gene.

```bash
awk '$3=="gene"' gencode.gtf > gencode_genes.gtf
```
- Running computeMatrix:

```bash
computeMatrix reference-point \
 -R gencode_genes.gtf \
 -S sample1.bw sample2.bw \
 -o chips_over_TSS \
 --outFileNameMatrix chips_over_TSS.mtx \
 --outFileSortedRegions chips_over_TSS.bed \
 -a 2000 -b 2000 \
 --skipZeros \
 -p 16                      
```

Options `outFileNameMatrix` and `outFileSortedRegions` are optional but are useful for subsequent examination of regions or reporting. 

- Other tips
  - can set separate yMin/yMax for multiple samples. e.g. `--yMin -0.03 -0.035 -0.04 --yMax -0.01 -0.01 -0.02`






