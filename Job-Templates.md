# Regular jobs

```
#!/mnt/research/quantgen/tools/scripts/Rscript_login_shell_wrapper
#SBATCH --job-name=myJob
#SBATCH --time=4:00:00
#SBATCH --cpus-per-task=1
#SBATCH --mem=20gb
#SBATCH --output=/mnt/research/quantgen/logs/%j

message("Hello World!")
```

# Array jobs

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

# Job Defaults

For typical R jobs, there is no need to specify the following parameters:

- `--nodes=1`
- `--ntasks=1`