# Dale's pipeline
```common_stages.py```
- Update trimmomatic to fastp
- Discuss filters in script (eg. mapq values)
- picard: remove duplicates flag can be removed so that qc can be run with dedup vs no dedup
- Consider replacing ataqv with R package that Kai and Simon use

```peak calling```
- Allow for specification of effective genome size (for different species), right now it is human by default
- Kai uses genrich for ATAC-seq rather than macs2
- Switch from macs2 to macs3 (macs3 is actively being managed)
- For paired-end ChIP-seq use BAMPE - for ATAC-seq, you can treat it as single end if you are interested in motif finding (as this will include mostly NF regions, whereas paired end will include all nucleosomes)
- 


# Alignment

# 