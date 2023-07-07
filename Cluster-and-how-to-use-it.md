## List of storage locations

In the table below, replace `username` by your actual username.

| Nickname | Path | Capacity | Recommended usage |
|:-|:-|:-|:-|
| HOME | `/home/username/` | 100 GB | Store codes, configuration files, scripts, install Anaconda, etc. |
| POOL | `/pool001/username/` | 1TB | Store results, figures, catalogs **to save**. | 
| NOBACKUP | `/nobackup1/username/` | 1TB | Load/download (with faster connection) data. This partition is **not saved** and should be considered a dynamic folder to "store temporary stuff". |
| WFRANKLAB001 | `/nfs/wfranklab001/` | 230TB? (shared) | Store **raw data** (make copies in your home folder to process the data). |
| WFRANKLAB002 | `/nfs/wfranklab002/` | 230TB? (shared) | Store **raw data** (make copies in your home folder to process the data). |

## List of storage locations

| Partition | Resources | Recommended usage | Priority |
|:-|:-|:-|:-|
| `sched_mit_erl` | 25 CPU nodes w/48 cores each | Any general purpose computing that can benefit from a lot of CPU cores | EAPS Geophysics |
| `sched_mit_wfrank` | 2 GPU nodes w/4 GPUs each | Anything needing GPUs | Us |

## Run jobs with SLURM

Never run codes or download data on the `eofe` cluster directly, always use `slurm` job scheduler!

EAPS MIT uses SLURM to run jobs on the cluster. Some basic commands to run/check jobs with SLURM are:
* SBATCH: `#SBATCH` is a command used in your sbatch file to indicate the resources to create your job (see file [example.sbatch](https://github.com/beridel/tecto_wiki/blob/main/example.sbatch))
* SQUEUE: `squeue -u username` gives info about your current jobs
* SINFO or SCONTROL: `sinfo` gives info about nodes and partitions; `scontrol` gives info about the state of jobs, partitions, etc (more detailed than `sinfo`)


To have complete documentation, [click here](https://engaging-web.mit.edu/eofe-wiki/the_cluster_and_slurm/).

For the Engaging OnDemand dashboard, [click here](https://engaging-ood.mit.edu/pun/sys/dashboard/).