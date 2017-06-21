## Install SV callers

* install [conda](https://conda.io/docs/install/quick.html) via [Miniconda](https://conda.io/miniconda.html) installer (with python 2.7 or 3.6, 64-bit Linux)
```
wget https://repo.continuum.io/miniconda/Miniconda2-latest-Linux-x86_64.sh # python 2.7
# wget https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh # python 3.6
bash Miniconda2-latest-Linux-x86_64.sh
conda upgrade conda
```

* set up [bioconda](https://bioconda.github.io) channels
```
conda config --add channels conda-forge
conda config --add channels defaults
conda config --add channels r
conda config --add channels bioconda
```

* create & activate a new environment e.g. `sv-callers` and install the tools into it
```
conda create --name sv-callers
source activate sv-callers
conda install manta delly lumpy-sv gridss sambamba samblaster pysam bwa R # N.B. samtools/bcftools installed as dependencies
```
## Test runs

**Compute infra**: HPC at UMC (CentOS Linux rel.7.3)

**Software (version)**
* manta (1.1.0)
* delly (0.7.7)
* lumpy-sv (0.2.13)
* gridss (1.3.4)
* samtools (1.4.1)
* sambamba (0.6.6)
* samblaster (0.1.24)
* bcftools (1.4.1)
* bwa (0.7.15)
* pysam (0.11.2.2)
* R (3.3.2)

|sv caller|implementation|parallelism|I/O file formats|
|----|--------------|-----------|---|
|[Manta](https://github.com/Illumina/manta)|Python/C++|SIMD, jobs/tasks (SGE using [pyFlow](https://github.com/Illumina/pyflow))|BAM,CRAM / VCF
|[DELLY](https://github.com/dellytools/delly)|C/C++|threads ([OpenMP](http://www.openmp.org/))|BAM / BCF|
|[LUMPY](https://github.com/arq5x/lumpy-sv)|C++|-|BAM / VCF|
|[GRIDSS](https://github.com/PapenfussLab/gridss)|Python/Java|SIMD, threads|BAM,CRAM / VCF,BCF|

**Data set**
* prostate cancer Illumina data: `/hpc/cog_bioinf/ridder/users/akuzniar`
* input files (FASTA/BAM/CRAM + index files):
  * `VCAP_dedup.realigned.bam`(79GB)->`chr21_pairs.bam|cram`(1.6GB|0.7GB)
  * `Homo_sapiens.GRCh37.GATK.illumina.fasta`(3GB)

Note: To work on a subset of the human genome (e.g. chr.21) select _proper read pairs_.

**Use BAM or CRAM**
```
export DATA_DIR=/hpc/cog_bioinf/ridder/users/akuzniar && cd $DATA_DIR
samtools view -bh -@ 8 -f 2 -o chr21_pairs.bam VCAP_dedup.realigned.bam 21
samtools index -@ 8 chr21_pairs.bam # create index file (.bai)
```
or

```
samtools view -C -@ 8 -f 2 -C -T Homo_sapiens.GRCh37.GATK.illumina.fasta -o chr21_pairs.cram chr21_pairs.bam # 
samtools index -@ 8 chr21_pairs.cram # create index file (.crai)
```

Alternatively, use `sambamba` (with BAM/CRAM) instead of `samtools`.

`sambamba view -o chr21.bam -f bam -F "proper_pair" -t 8 VCAP_dedup.realigned.bam 21 # or with -f cram`

**Check read pairs statistics**

```
samtools flagstat chr21_pairs.bam
20672736 + 0 in total (QC-passed reads + QC-failed reads)
37338 + 0 secondary
0 + 0 supplementary
1637676 + 0 duplicates
20672736 + 0 mapped (100.00% : N/A)
20635398 + 0 paired in sequencing
10317699 + 0 read1
10317699 + 0 read2
20635398 + 0 properly paired (100.00% : N/A)
20635398 + 0 with itself and mate mapped
0 + 0 singletons (0.00% : N/A)
0 + 0 with mate mapped to a different chr
0 + 0 with mate mapped to a different chr (mapQ>=5)
```

**Run Manta**

```
cd $DATA_DIR && source activate sv-callers # if not done already
configManta.py --bam=chr21_pairs.bam --reference=Homo_sapiens.GRCh37.GATK.illumina.fasta --runDir=. # or with --bam=chr21_pairs.cram
echo "./runWorkflow.py -m local -j 8" | qsub -N manta -cwd -l h_rt=00:15:00 -l h_vmem=1G -pe threaded 8
watch --interval 10 qstat # monitor job status every 10s
```

**Run GRIDSS**

```
cd $DATA_DIR && source activate sv-callers # if not done already
gridss gridss.CallVariants --help
qsub -N gridss -cwd -V -l h_vmem=32G -l h_rt=01:00:00 -pe threaded 8 gridss.sh
```
Note: use this [gridss.sh](https://github.com/GooglingTheCancerGenome/sv-callers/tree/master/scripts/gridss.sh) script

**Run DELLY**

```
cd $DATA_DIR && source activate sv-callers # if not done already
# enable multi-threading at sample-level, requires more than one BAM file
# export OMP_NUM_THREADS=[N]
# qsub ... -pe threaded [N]
SV_TYPES=(DEL DUP INV BND INS)
for t in "${SV_TYPES[@]}"
do
   echo "delly call -t $t -g Homo_sapiens.GRCh37.GATK.illumina.fasta -o delly_chr21_${t}.bcf -x chr21.excl.tsv chr21_pairs.bam" | qsub -N delly-$t -cwd -V -l h_rt=01:00:00 -l h_vmem=1G
done
```
Note: DELLY needs to be called for each SV type separately.

**Run LUMPY**

```
cd $DATA_DIR && source activate sv-callers # if not done already
echo "lumpyexpress -B chr21_pairs.bam -o lumpy_chr21_pairs.vcf" | qsub -N lumpy -cwd -V -l h_rt=01:00:00 -l h_vmem=10G
```

**Summary**

|sv caller|# threads|runtime|memory use|
|---------|---------|-------|----------|
|Manta    |1/8/16      |12m 39s/3m 7s/1m 52s|808/297/510M|
|DELLY    |1        |_DEL_: 20m 19s/_DUP_: 1m 29s/_INV_: 1m 4s/_INS_ :1h 3m/_BND_: 56s|57/58.4/48.5/55M/48.5M|
|LUMPY    |1        ||
|GRIDSS   |8        |1h 14m |12G       |


Note: In DELLY the multi-threaded parallelism works only if multiple BAM files are used. Its runtime performance can be further improved (>15%) using core binding (data locality).

Show job accounting log:

`qacct -j [job_id|job_name]`