# SLURM

Slurm (**Simple Linux Utility for Resource Management**) is an open source, fault-tolerant, and highly scalable cluster management and job scheduling system for large and small Linux clusters

## Submit a Job

*  **sbatch** – Submit a script for later execution (batch mode)
```bash
sbatch [LAUNCHER-NAME].sh
```
See a launcher example [here](https://github.com/latinxinai/gpu-access/blob/main/launchers/pt_launcher.sh)

*  **squeue** – Report job and job step status

to see the status run  
```bash
squeue
```
to cancel a job rub  `scancel [JOBID]`


## Example

```bash
$ sbatch mono-launcher.sh 
Submitted batch job 1951
$ squeue 
             JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON)
              1951   student monogeni    umoya  R       0:10      1 dgxa100jal

#to cancel a job use 
$ scancel  1951
``` 

---
## Other SLURM commands
*  salloc – Create job allocation and start a shell to use it (interactive mode)
*  srun – Create a job allocation (if needed) and launch a job step (typically an MPI job)
*  sattach – Connect stdin/out/err for an existing job or job step


More information[slurm-slides](https://www.open-mpi.org/video/slurm/Slurm_EMC_Dec2012.pdf)