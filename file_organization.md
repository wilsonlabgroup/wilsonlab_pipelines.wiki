# File organization

## Downloading sequencing data from TCAG

Using command line tool:

```bash
mdwilson/external/tcag-client-1.4.2 
```
Rename downloaded directory to the submission ID

Download up-to-date inventory table:

Run renaming script to rename files based on inventory table:

Back up `.ora` files onto dropbox:
- Rename .ora file and then copy to Dropbox [Wilson Lab's shared workspace/repository/](https://www.dropbox.com/work/Wilson%20Lab's%20shared%20workspace/repository/original_tar) so they are backed up

Convert `.ora` files to `fastq.gz` and do your processing
- Remove your fastq.gz files from the cluster once you are done (**make sure your files are backed up**)

Dump unassigned reads to Dropbox (if not needed)

## Genome versions

Shared genomes that can be used are in `mdwilson/genomes/`

Genomes are named based on 4 letters for species:
- eg. human: hsap
- eg. mouse: mmus


