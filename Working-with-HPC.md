Working with HPC
# useful HPC tricks
## Set up no password login from a trusted device 
1. Create public and private keys using ssh-key-gen on local-host

`ssh-keygen`

2. Copy the public key to remote-host using ssh-copy-id

`ssh-copy-id -i ~/.ssh/id_rsa.pub username@data.ccm.sickkids.ca`

3. login and you shouldn't need password again

## Mounting hpc directories

Mounting the remote directory allows you to access it from a local machine, making it easier to transfer and view data.

- Make a directory for mounting:

`sudo mkdir /mnt/mdwilson`  or use whatever directory you like 

- mount the SMB share (preferred):

See hpc wiki: https://hpc.ccm.sickkids.ca/w/index.php/HPC_FAQ `SMB` section for more details

`sudo mount -t cifs -o username="username" //carbon14.research.sickkids.ca/mdwilson /mnt/mdwilson`

- Mount with sshfs:

`sudo sshfs -o allow_other username@data.ccm.sickkids.ca:/hpf/largeprojects/mdwilson /mnt/mdwilson`

You can also access the hpc and transfer data using tools like FileZilla or Cyberduck.

# Using R studio on the cluster

## Setting proxy and start Rstudio

Follow the instruction on the [hpc wiki page](https://hpc.ccm.sickkids.ca/w/index.php/HPC_FAQ#Rstudio_on_the_HPC) to set up an HTTP sock proxy. (This works with Firefox but doesn't seem to work with Chromium based browsers.)

After that, start a SLURM interactive job, adjust the resource requirements accordingly. For example:

```bash
srun -N 1 -c 1 --mem=16g --time 24:00:00 --tmp 10g --pty bash
```

Load modules and start Rstudio:
```bash
module load rstudio/4.4.0
rstudio
```

`rstudio/4.4.0` points to a singularity image with R v4.4 and Seurat V5 installed. 

**Instead**, a more customized singularity image is available in `mdwilson/containers`. This image has `Signac` and a few more commonly required system packages installed. 

Launching this image:
`module load rstudio/4.4.0;export XDG_DATA_HOME=/hpf/largeprojects/mdwilson/user;/hpf/largeprojects/mdwilson/containers/rstudio_user` 

**Set `XDG_DATA_HOME` **to avoid R files automatically generated in user home directory, which has limited space. 

You should see messages like this:

![image](https://github.com/user-attachments/assets/c0e4bfec-ce84-4c9a-9f66-674bd9ee34a2)

Type the `connect` info in browser's address bar, sign in with the username and one-time password. 

**NOTE:** the session becomes idle in one hour(?). Save frequently to prevent data loss.

## Install R packages in Custom directories

Instructions on [hpc wiki](https://hpc.ccm.sickkids.ca/w/index.php/HPC_FAQ#Installing_R_packages_to_a_custom_directory) 

You could set `R_LIBS_USER` to your custom directory in `.Renviron` (in your home directory) or `.bashrc`. The custom library directory will be available each time you run R on the hpc. You can have `.Renviron` file in each project directory for more flexible library installations.

## Editing the Singularity container

Here is an example of how the R 4.4.0 Singularity container was modified:

* Copy singularity container image to local: 

Need to copy from hpf tools directory to an accessible directory first 

* On your local machine, convert it into a sandbox (necessary?) 

`sudo singularity build --sandbox rstudio_4.4.0_latest_local rstudio_4.4.0_latest.sif` 

* Launch a writable instances and modify (install system and R packages)

`sudo singularity shell --writable rstudio_4.4.0_latest_local/ `

* build the image 

`sudo singularity build rstudio_4.4.0_latest_Jul4.sif rstudio_4.4.0_latest_local/` 

* copy back to hpf 

`cp rstudio_4.4.0_latest_Jul4.sif ~/mdwilson/containers/rstudio_4.4.0_latest_Jul4.sif `

 ## **Skipping workspace restoration** 

add `?restore_workspace=0` after the URL. For example `http://cn200.ccm.sickkids.ca:58939/?restore_workspace=0`

This is useful when rstudio server tries to load a large session or a previously abnormally terminated session and gets stuck. It will start the r session in safe mode and won't try to restore the workspace.







