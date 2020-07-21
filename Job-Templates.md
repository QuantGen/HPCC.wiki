## Shell Scripts

### Regular Jobs

```
#!/usr/bin/env bash
#SBATCH --job-name=myJob
#SBATCH --time=4:00:00
#SBATCH --mem=20gb
#SBATCH --output=/mnt/research/quantgen/logs/%j

echo "Hello World!"
```

### Array Jobs

```
#!/usr/bin/env bash
#SBATCH --job-name=myJob
#SBATCH --time=4:00:00
#SBATCH --mem=20gb
#SBATCH --output=/mnt/research/quantgen/logs/%A_%a
#SBATCH --array=1-5

echo "Hello World!"
```


## R Scripts

These templates combine submission script and R code. You can still have a separate submission script that makes use `R CMD BATCH` or preferably `Rscript`. Arguments can be passed as environment variables, for example using `sbatch --export=ALL,NAME=VALUE` and `Sys.getenv("NAME")` in R.

### Regular Jobs

```
#!/usr/bin/env Rscript
#SBATCH --job-name=myJob
#SBATCH --time=4:00:00
#SBATCH --mem=20gb
#SBATCH --output=/mnt/research/quantgen/logs/%j

message("Hello World!")
```

### Array Jobs

```
#!/usr/bin/env Rscript
#SBATCH --job-name=myJob
#SBATCH --time=4:00:00
#SBATCH --mem=20gb
#SBATCH --output=/mnt/research/quantgen/logs/%A_%a
#SBATCH --array=1-5

message("Hello World!")
```

## Job Defaults

For typical R jobs, there is no need to specify the following parameters:

- `--nodes=1`
- `--ntasks=1`
- `--cpus-per-task=1`