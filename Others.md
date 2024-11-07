# Uploading files for EBI Annotare submission 

[Instructions](https://www.ebi.ac.uk/fg/annotare/help/ftp_upload.html) from annotare.  

Bash script for uploading multiple files over FTP: `upload.sh`

```bash
#!/bin/bash

for f in `cat $1`
do
echo $i
ftp -inv ftp-private-2.ebi.ac.uk << EOF
user aexpress aexpress1
cd $2
put $f `basename $f`
EOF
done
```

Usage:

```bash
upload.sh files.txt ftp_directory
```

`files.txt`:  a text file with full path to all files to be uploaded

`ftp_directory`: the directory on annotare FTP (looks like this: `ibtd1rmo-20r7k3g747sup`)


**NOTE**: while uploading from hpc data node worked, got "MD5 error" when importing. Uploading on a local desktop from mounted directory worked fine.
