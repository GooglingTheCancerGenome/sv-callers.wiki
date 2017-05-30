### Install [conda](https://conda.io/docs/install/quick.html) on Linux
```
wget https://repo.continuum.io/miniconda/Miniconda2-latest-Linux-x86_64.sh
bash Miniconda2-latest-Linux-x86_64.sh
conda upgrade conda
```

### Set up [bioconda](https://bioconda.github.io) channels
```
conda config --add channels conda-forge
conda config --add channels defaults
conda config --add channels r
conda config --add channels bioconda
```

### Install the tools into newly created `sv-callers` environment.
```
conda create --name sv-callers
source activate sv-callers
conda install manta delly lumpy-sv gridss
```
### Test environment
**Hardware**: HPC infrastructure at UMC

**Software (version)**:
* manta (1.1.0)
* delly (0.7.7)
* lumpy-sv (0.2.12)
* gridss (1.3.4)

**Data set**:
* prostate cancer Illumina data
* DATA_DIR: `/hpc/cog_bioinf/ridder/users/akuzniar`
* original files: `VCAP_dedup.realigned.bam`, `Homo_sapiens.GRCh37.GATK.illumina.fasta`
* post-processed files (using `samtools` & `seqretsplit` [EMBOSS]; incl. indexed files `.bai` and `.fai`)
   * chr.21 used only: `chr21_hdr.bam`, `21.fasta`

**Manta**

```
export DATA_DIR=/hpc/cog_bioinf/ridder/users/akuzniar
configManta.py --bam=$DATA_DIR/chr21_hdr.bam --reference=$DATA_DIR/21.fasta --runDir=. # or --tumorBam?
echo "./runWorkflow.py -m local -j 1" | qsub -cwd -N manta
watch --interval 10 qstat # monitor job status every 10s
```

