### Description

Here we describe the deployment of a scientific workflow for detecting structural variants (SVs) in whole-genome samples. See the graphical representation of this SV calling workflow for one tumor/normal sample pair (donor).

![SV workflow](https://github.com/GooglingTheCancerGenome/sv-callers/blob/master/doc/sv_calling_workflow.png)

**Install dependencies**
- conda (via [Miniconda3](https://conda.io/miniconda.html) installer)
- snakemake (v4.7.0)

```bash
conda create -n wf snakemake=4.7.0
source activate wf
conda install -c nlesc xenon-cli # optional but recommended;)
git clone https://github.com/GooglingTheCancerGenome/sv-callers.git
cd sv-callers/snakemake/sv-calling
```

**Run workflow**
- **compute infrastructure**: SGE- and SLURM-based clusters
- **input**:
   - tumor/normal sample pairs (in `.bam` incl. index files)
   - reference genome (in `.fasta` inc. index files)
- **output**: somatic SVs (in `.vcf` incl. index files)

N.B. One pair of T/N samples requires eight SV calling jobs (i.e. 1 x Manta + 1 x LUMPY + 1 x GRIDSS + 5 x DELLY) and one DELLY post-processing job

_SGE cluster_

```bash
#   dummy run: set echo_run=1 (default)
#   SV calling:
#     set echo_run=0 and increase the runtime limit e.g. to 60 (in minutes)
#     or selectively enable_callers="['manta','delly']" etc.
snakemake -C echo_run=1 --use-conda --latency-wait 30 --jobs 9 --jobname smk.{rule}.{jobid} \
--cluster "qsub -cwd -pe threaded {threads} -l h_rt=00:01:00 -l h_vmem={resources.mem_mb}M -l tmpspace={resources.tmp_mb}M" &>smk.log&
```

_SLURM cluster_

```bash
snakemake -C echo_run=1 --use-conda --latency-wait 30 --jobs 9 --jobname smk.{rule}.{jobid} \
--cluster "sbatch --workdir=. --cpus-per-task={threads} --time-min=1 --mem={resources.mem_mb} --tmp={resources.tmp_mb}M" &>smk.log&
```

_Unified access to compute/storage resources through Xenon CLI_

```bash
# SGE cluster
snakemake -C echo_run=1 --use-conda --latency-wait 30 --jobs  9 \
--cluster 'xenon scheduler gridengine --location local:// submit --name smk.{rule} --inherit-env --option parallel.environment=threaded --option parallel.slots={threads} --max-run-time 1 --max-memory {resources.mem_mb} --working-directory . --stderr stderr-\\\$JOB_ID.log --stdout stdout-\\\$JOB_ID.log' &>smk.log&

# SLURM cluster
snakemake -C echo_run=1 --use-conda --latency-wait 30 --jobs  9 \
--cluster 'xenon scheduler slurm --location local:// submit --name smk.{rule} --inherit-env --procs-per-node {threads} --start-single-process --max-run-time 1 --max-memory {resources.mem_mb} --working-directory . --stderr stderr-%j.log --stdout stdout-%j.log' &>smk.log&
```

**Known issues**: [#54](https://github.com/NLeSC/xenon-cli/issues/54), [#57](https://github.com/NLeSC/xenon-cli/issues/57#issuecomment-365651549)