### Description

Here we describe the deployment and execution of the SV calling workflow on SGE- and SLURM-based clusters.

**Install dependencies**
- conda (via [Miniconda3](https://conda.io/miniconda.html) installer)
- snakemake (v4.4.0)

```bash
conda create -n wf snakemake
source activate wf
```

**Run workflow**

```bash
# submit SGE jobs
snakemake --use-conda --latency-wait 30 --jobs 8 --jobname wf.{rule}.{jobid} --cluster "qsub -cwd -V -pe threaded {threads} -l h_rt=24:00:00 -l h_vmem={resources.mem_mb}M"

# submit SLURM jobs
snakemake --use-conda --latency-wait 30 --jobs 8 --jobname wf.{rule}.{jobid} --cluster "sbatch --workdir=. --export=ALL -n {threads} --time-min=1440 --mem={resources.mem_mb}"
```
