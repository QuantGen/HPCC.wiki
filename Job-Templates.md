# Regular jobs

## myJob.batch

```
#!/usr/bin/bash --login
#SBATCH --job-name=myJob
#SBATCH --time=4:00:00
#SBATCH --cpus-per-task=1
#SBATCH --mem=20gb
#SBATCH --output=/mnt/research/quantgen/logs/%j
#SBATCH --mail-type=FAIL,BEGIN,END

cd $SLURM_SUBMIT_DIR
Rscript myJob.R
```

# Array jobs

## myJob.batch

```
#!/usr/bin/bash --login
#SBATCH --job-name=myJob
#SBATCH --time=4:00:00
#SBATCH --cpus-per-task=1
#SBATCH --mem=20gb
#SBATCH --output=/mnt/research/quantgen/logs/%A_%a
#SBATCH --mail-type=FAIL,BEGIN,END
#SBATCH --array=1-5

cd $SLURM_SUBMIT_DIR
Rscript myJob.R $SLURM_ARRAY_TASK_ID
```

## myJob.R

```
args <- commandArgs(trailingOnly = TRUE)
arrayID <- args[1]
```

# Job Defaults

For typical R jobs, there is no need to specify the following parameters:

- `--nodes=1`
- `--ntasks=1`