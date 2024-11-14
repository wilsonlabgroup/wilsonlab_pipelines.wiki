# Data processing

## Trim 

Trim reads with `fastp` as described in xxx

## Alignment
### STAR

### HISAT2 (optional)

## Quantification
### Salmon
### FeatureCounts

## de novo transcriptome assembly
### StringTie

## QC
### fastqc (see xxx)
### rnaseqc
[https://github.com/getzlab/rnaseqc](https://github.com/getzlab/rnaseqc)

* Generate a "collapsed" gtf file 

The tool requires a gtf file with all isoforms for a gene collapsed into one "transcript". 

```bash
python3 /hpf/largeprojects/mdwilson/external/collapse_annotation.py gtf/gencode.gtf gencode.collapsed.gtf --collapse_only
```

`--collpase_only` flag to skip the removal of overlapping genes on different strands. This option should be relevant for the majority of current datasets. 

* running `rnaseqc`

```bash
/hpf/largeprojects/mdwilson/external/rnaseqc.v2.4.0.linux gencode.collapased.gtf sample_name.bam output_dir --stranded=RF
```

`RF` is the most common mode for stranded libraries. 

Checkout [this github page](https://github.com/igordot/genomics/blob/master/notes/rna-seq-strand.md) for more information on RNAseq strandedness and how it is denoted by different tools. 







