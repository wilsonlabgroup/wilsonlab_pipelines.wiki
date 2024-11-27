# Downloading sequencing data from TCAG

* **Using the command line tool:**

```bash
mdwilson/external/tcag-client-1.4.2 -p TCAG_sequencing_folderID:/ 
```
Download to `mdwilson/repository_V2/original_tar`

* **Rename downloaded directory to the submission ID**

Example:

```bash
mv 1104I7P BOU26682
```


* **Download up-to-date inventory table:**

Save the inventory file in `mdwilson/repository_V2`. It should be named with a date. The old inventory files could be move to `mdwilson/repository_V2/archive_inventory/`


* **Run renaming script to rename files based on inventory table:**

Make sure the downloaded files have `WL_number` as a prefix. The script uses this prefix to extract information from the inventory table

```bash
/mdwilson/scripts/utils/rename_sc.py -h
usage: rename_sc.py [-h] -i INVENTORY [-r] -t TECH_REP_PREFIX [-p PREFIX] [--ext EXT]

optional arguments:
  -h, --help            show this help message and exit
  -i INVENTORY, --inventory INVENTORY
                        Name of inventory spreadsheet
  -r, --run             Flag to actually perform renaming, otherwise, just print old_name/new_name pairs
  -t TECH_REP_PREFIX, --tech-rep-prefix TECH_REP_PREFIX
                        DSC for Donnelly and TCAG for TCAG
  -p PREFIX, --prefix PREFIX
                        Prefix for lab ID, default to WL
  --ext EXT             Extension used to search files. Default is .fastq.gz
```

Run in the directory with fastq/ora files. Example usage:

```bash
~/mdwilson/scripts/utils/rename_sc.py -i ~/mdwilson/repository_V2/sequencing_inventory_wilson_lab_2024-08-06_16-05-23.csv -t TCAG --ext .fastq.ora
```
This outputs the old and new file names. Adding flag `-r` will execute the renaming.

* **Back up `.ora` files onto dropbox:**

Copy renamed .ora files to Dropbox [Wilson Lab's shared workspace/repository/](https://www.dropbox.com/work/Wilson%20Lab's%20shared%20workspace/repository/original_tar) so they are backed up

* **Convert `.ora` files to `fastq.gz` and do your processing**

```bash
~/mdwilson/external/bin/orad --ora-reference ~/mdwilson/external/orad_2_6_1/oradata file.fastq.ora 
```

Remove your fastq.gz files from the cluster once you are done (**make sure your files are backed up**)

Dump unassigned reads to Dropbox (if not needed)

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


