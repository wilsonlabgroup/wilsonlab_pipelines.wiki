# Downloading sequencing data from TCAG

Using the command line tool:

```bash
mdwilson/external/tcag-client-1.4.2 -p TCAG_sequencing_folderID:/ 
```
Download to `mdwilson/repository_V2/original_tar`

Rename downloaded directory to the submission ID

Example:

```bash
mv 1104I7P BOU26682
```
Log into an interactive node on the cluster

Run renaming script to rename files based on inventory table:
Make sure the downloaded files have a PI code like `WL_number` as a prefix. The script uses this prefix 
to extract information from the inventory table

```bash
~/mdwilson/scripts/utils/rename_sc_googlesheets.py -h
usage: rename_sc_googlesheets.py [-h] -i INVENTORY [-r] -t TECH_REP_PREFIX [-p PREFIX] [--ext EXT] [--log [LOG]]
                                 [--url URL]

Rename sequencing files based on sample inventory.

optional arguments:
  -h, --help            show this help message and exit
  -i INVENTORY, --inventory INVENTORY
                        Inventory CSV filename or 'auto' to download
  -r, --run             Actually perform renaming, otherwise just print planned renames
  -t TECH_REP_PREFIX, --tech-rep-prefix TECH_REP_PREFIX
                        Tech rep prefix, e.g. DSC or TCAG
  -p PREFIX, --prefix PREFIX
                        Prefix for sample IDs (default: WL)
  --ext EXT             File extension to look for (use 'all' to include all supported)
  --log [LOG]           Optional log filename (default: rename_log.txt if flag is used)
  --url URL             Custom Google Sheets CSV URL (optional)
```

Run in the directory with fastq/ora files. Example usage:

```bash
~/mdwilson/scripts/utils/rename_sc_googlesheets.py -i auto -t TCAG -p WL 
```
This outputs the old and new file names into a log file named with '--log'. Adding flag `-r` will execute the renaming.

Back up `.ora` files onto dropbox: (https://www.dropbox.com/work/Wilson%20Lab's%20shared%20workspace/repository/fastq) 
Note that this requires you to have a dropbox folder mounted with rclone.

```bash
rclone copy -v . \
  --include "*.fastq.ora" \
   "mydropbox:/Wilson Lab's shared workspace/repository/fastq/WL4000-WL4501" #insert the necessary 500block file folder here
```

Convert `.ora` files to `fastq.gz`
* **You can convert individual files like so*

```bash
~/mdwilson/external/bin/orad --ora-reference ~/mdwilson/external/orad_2_6_1/oradata file.fastq.ora 
```
* **You can also convert using the script run_orad_parallel.py in the scripts/utils/ folder this detects all .fastq.ora in the folder it is invoked in.

```bash
~/mdwilson/scripts/utils/run_orad_parallel.py  
```
Dump unassigned reads to Dropbox (https://www.dropbox.com/home/Wilson%20Lab's%20shared%20workspace/repository/fastq/Unassigned) in a subfolder named with the LIMS ID

# use `rclone` to mount dropbox and transfer data 

## Follow the [instructions](https://ostechnix.com/mount-dropbox-using-rclone-in-linux/) to set up a remote. 

## Optional: mount dropbox using `rclone mount`.

 This step is not necessary but makes it convenient to browse data. 

example: `rclone mount mydropbox:/ ~/dropbox/`

Add the `/` to be able to mount the `teams` and `shared work space` folders. 

## copy data

`rclone copy -v ~/mdwilson/huayun/test_rclone mydropbox:/Wilson\ Lab\'s\ shared\ workspace/archive/test_rclone`

This will copy the content of `test_rclone` to the remote directory `test_rclone`

If dropbox is mounted, `rsync` could also be used. 

# Using the hpc archive space

## Access the archive space

Instructions can be found on the [Sickkids HPC wiki] (https://hpc.ccm.sickkids.ca/w/images/1/1c/HPC_Archive_Storage_Getting_Started-dec292019.pdf)

Directory: `/resarchivezone/mdwilson_grp/ccmarchivea`



# Genome folder organization and versions

Shared genomes that can be used are in `mdwilson/genomes/`

Genomes are named based on 4 letters for species:
- eg. human: hsap
- eg. mouse: mmus


