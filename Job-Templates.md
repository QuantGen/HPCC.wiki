Slurm does not run jobs in a login shell anymore, which means that our shared configuration files are not automatically loaded. It is therefore very important to start shell scripts with `#!/usr/bin/bash --login` and R scripts with `#!/mnt/research/quantgen/tools/scripts/Rscript_login_shell_wrapper`, otherwise the job will not have access to R and other tools used in the group.

## Shell Scripts

### Regular Jobs

```
#!/usr/bin/bash --login
#SBATCH --job-name=myJob
#SBATCH --time=4:00:00
#SBATCH --cpus-per-task=1
#SBATCH --mem=20gb
#SBATCH --output=/mnt/research/quantgen/logs/%j

echo "Hello World!"
```

### Array Jobs

```
#!/usr/bin/bash --login
#SBATCH --job-name=myJob
#SBATCH --time=4:00:00
#SBATCH --cpus-per-task=1
#SBATCH --mem=20gb
#SBATCH --output=/mnt/research/quantgen/logs/%A_%a
#SBATCH --array=1-5

echo "Hello World!"
```


## R Scripts

These templates combine submission script and R code. You can still have a separate submission script that makes use `R CMD BATCH` or preferably `Rscript`. Arguments can be passed as environment variables using `sbatch --export="NAME=VALUE"` and `Sys.getenv("NAME")` in R.

### Regular Jobs

```
#!/mnt/research/quantgen/tools/scripts/Rscript_login_shell_wrapper
#SBATCH --job-name=myJob
#SBATCH --time=4:00:00
#SBATCH --cpus-per-task=1
#SBATCH --mem=20gb
#SBATCH --output=/mnt/research/quantgen/logs/%j

message("Hello World!")
```

### Array Jobs

```
#!/mnt/research/quantgen/tools/scripts/Rscript_login_shell_wrapper
#SBATCH --job-name=myJob
#SBATCH --time=4:00:00
#SBATCH --cpus-per-task=1
#SBATCH --mem=20gb
#SBATCH --output=/mnt/research/quantgen/logs/%A_%a
#SBATCH --array=1-5

message("Hello World!")
```

## Job Defaults

For typical R jobs, there is no need to specify the following parameters:

- `--nodes=1`
- `--ntasks=1`