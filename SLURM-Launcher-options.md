```bash
#!/bin/bash
#SBATCH --job-name=my_job             # Job name
#SBATCH --output=output.%j.txt        # Output file with job ID
#SBATCH --error=error.%j.txt          # Error file with job ID
#SBATCH --partition=your_partition    # Partition (queue) to run the job
#SBATCH --nodes=1                     # N of nodes
#SBATCH --ntasks=1                    # N of tasks (MPI processes)
#SBATCH --cpus-per-task=4             # N of CPU cores per task
#SBATCH --mem=8GB                     # Memory per node
#SBATCH --time=01:00:00               # Walltime (hh:mm:ss)
#SBATCH --gres=gpu:1                  # Number of GPUS
#SBATCH --nodelist=dgxa100jal         # Name of the node
```