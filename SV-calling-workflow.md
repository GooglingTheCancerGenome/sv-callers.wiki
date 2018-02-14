### Description

Here we describe the deployment and execution of a SV calling workflow on SGE- and SLURM-based clusters.
See the graphical representation of this workflow for one tumor/normal sample pair.

![SV workflow](https://github.com/GooglingTheCancerGenome/sv-callers/blob/master/snakemake/sv-calling/sv_workflow.svg)

**Install dependencies**
- conda (via [Miniconda3](https://conda.io/miniconda.html) installer)
- snakemake (v4.5.0)

```bash
conda create -n wf snakemake=4.5.0
source activate wf
conda install -c nlesc xenon-cli # optional but recommended;)
git clone https://github.com/GooglingTheCancerGenome/sv-callers.git && cd sv-callers/snakemake/sv-calling
```

**Run workflow**
- compute infrastructure: SGE and SLURM clusters
- input: (T)umor/(N)normal sample pairs (in `.bam` files) and a reference genome (in `.fasta` file)
- output: somatic SVs (in `.vcf` files)

Note: One T/M sample pair requires 8 jobs (= 1 x manta + 1 x lumpy + 1 x gridss + 5 x delly).

_SGE cluster_

```bash
#   vanilla run: set echo_run=1 (default)
#   SV calling: set echo_run=0 and increase the runtime limit e.g. to 60 (in minutes) 
snakemake -C echo_run=1 --use-conda --latency-wait 30 --jobs 8 --jobname smk.{rule}.{jobid} \
--cluster "qsub -cwd -pe threaded {threads} -l h_rt=00:01:00 -l h_vmem={resources.mem_mb}M -l tmpspace={resources.tmp_mb}M" &>log&
```

_SLURM cluster_

```bash
snakemake -C echo_run=1 --use-conda --latency-wait 30 --jobs 8 --jobname smk.{rule}.{jobid} \
--cluster "sbatch --workdir=. --cpus-per-task={threads} --time-min=1 --mem={resources.mem_mb} --tmp={resources.tmp_mb}M" &>log&
```

_Any cluster_

```bash
# submit jobs via xenon to different clusters/schedulers (e.g. `gridengine` or slurm`)
snakemake -C echo_run=1 --use-conda --latency-wait 30 --jobs  8 --jobname smk.{rule}.{jobid} \
--cluster "xenon scheduler gridengine --location local:// submit --inherit-env --option parallel.environment=threaded --option parallel.slots={threads} --max-run-time 1 --working-directory . --stderr stderr.log --stdout stdout.log" &>log&
```
[IN PROGRESS]