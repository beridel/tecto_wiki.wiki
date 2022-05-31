## List of folders you can access on the cluster:

* HOME:  ~/home/username/      (100GB)  --> use space to store codes, configuration files, scripts, to download Anaconda, etc
* POOL:  /pool001/username/    (1TB)    --> use space to store results, figures, catalogs _**to save**_
* NOBACKUP:  /nobackup1/username/  (1TB)    --> use space to load/download (faster connection) data but is _**not saved**_, dynamic folder to "do stuff"
* WFRANKLAB:  /nfs/wfranklab001/    (230TB?) --> use space to store _**raw data**_ (make copies in your home folder to process the data)


## Run jobs with SLURM

Never run codes or download data on the eofe cluster directly, always use SLURM jobs!

EAPS MIT uses SLURM to run jobs on the cluster. Some basic commands to run/check jobs with SLURM are:
* SBATCH: `#SBATCH` is a command used in your sbatch file to indicate the resources to create your job (see file [example.sbatch](https://github.com/beridel/tecto_wiki/blob/main/example.sbatch))
* SQUEUE: `squeue -u username` gives info about your current jobs
* SINFO or SCONTROL: `sinfo` gives info about nodes and partitions; `scontrol` gives info about the state of jobs, partitions, etc (more detailed than `sinfo`)


To have complete documentation, [click here](https://engaging-web.mit.edu/eofe-wiki/the_cluster_and_slurm/).