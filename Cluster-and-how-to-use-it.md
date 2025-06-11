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

| Partition | Resources | Recommended usage | Time limit | Priority |
|:-|:-|:-|:-|:-|
| `sched_mit_erl` | 25 nodes (24 with 40 CPUs, 256GB; 1 with 24 CPUs, 128GB) | Any general purpose computing that can benefit from many CPU cores | 3 days | EAPS Geophysics |
| `sched_mit_wfrank` | 2 nodes with 4 GPUs each (1 with 40 CPUs, 191GB; 1 with 24 CPUs, 257GB) | GPUs computing | 3 days | William's Group |
| `mit_normal` | 52 nodes (various: 96/192 CPUs, 386–1547GB RAM) | Longer running batch and interactive jobs | 12H | ALL MIT |
| `mit_normal_gpu` | 62 nodes with 4 or 8 GPUs per node (various CPUs/memory) | Batch and interactive jobs needing GPUs | 6H | ALL MIT |
| `mit_quicktest` | 26 nodes (20 with 96 CPUs, 386GB; 6 with 192 CPUs, 1547GB) | Short batch and interactive jobs, meant for testing | 15min | ALL MIT |

To have a more detailed list of resources, [click here](https://orcd-docs.mit.edu/running-jobs/available-resources/)
You can also use the command `sinfo -p sched_mit_erl,sched_mit_wfrank, -O Partition,Nodes,CPUs,Memory,Gres -e` to have a quick reminder of resources for different partitions.

## Run jobs with SLURM

Never run codes or download data on the `eofe` cluster directly, always use `slurm` job scheduler!

EAPS MIT uses SLURM to run jobs on the cluster. Some basic commands to run/check jobs with SLURM are:
* SBATCH: `#SBATCH` is a command used in your sbatch file to indicate the resources to create your job (see file [example.sbatch](https://github.com/beridel/tecto_wiki/blob/main/example.sbatch))
* SALLOC: Use `salloc -p sched_mit_erl` to request a simple interactive job on the `sched_mit_erl` partition.
* SQUEUE: `squeue -u username` or `squeue --me` gives info about your current jobs
* SINFO or SCONTROL: `sinfo` gives info about nodes and partitions; `scontrol` gives info about the state of jobs, partitions, etc (more detailed than `sinfo`)

To have complete documentation, [click here](https://engaging-web.mit.edu/eofe-wiki/the_cluster_and_slurm/).

For the Engaging OnDemand dashboard, [click here](https://engaging-ood.mit.edu/pun/sys/dashboard/).