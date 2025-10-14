# Tips and info for using ODAP

## Submitting array jobs

ODAP is one giant node that has 1152 CPUs (type `nproc` to identify the number of CPUs). To parallelize, change the number of CPUs per task. To submit a batch job, do:

`#SBATCH --array=1-10`  
`#SBATCH --ntasks=1`  
`#SBATCH --cpus-per-task=16`