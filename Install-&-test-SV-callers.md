## Install SV callers

* install [conda](https://conda.io/docs/install/quick.html) on Linux
```
wget https://repo.continuum.io/miniconda/Miniconda2-latest-Linux-x86_64.sh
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

* install the tools into newly created `sv-callers` environment
```
conda create --name sv-callers
source activate sv-callers
conda install manta delly lumpy-sv gridss
```
## Test runs

**Hardware**: HPC infrastructure at UMC

**Software (version)**:
* manta (1.1.0)
* delly (0.7.7)
* lumpy-sv (0.2.12)
* gridss (1.3.4)
* samtools (1.4.1)

**Data set**:
* prostate cancer Illumina data
* DATA_DIR: `/hpc/cog_bioinf/ridder/users/akuzniar`
* original input files: `VCAP_dedup.realigned.bam`, `Homo_sapiens.GRCh37.GATK.illumina.fasta`
* processed files using [seqretsplit](http://emboss.sourceforge.net/docs/emboss_tutorial/node2.html#SECTION00212000000000000000) (only chr.21 selected) and [samtools](http://www.htslib.org/)

```
seqretsplit -sequence Homo_sapiens.GRCh37.GATK.illumina.fasta # split the genome: one file per chromosome
samtools faidx 21.fasta # create index file (.fai)
```

```
samtools view VCAP_dedup.realigned.bam -f 2 -o chr21_pairs.sam 21 # write proper read pairs in (header-less) SAM
samtools view -H VCAP_dedup.realigned.bam | perl -lne 'print if /\@HD|SN:21|\@PG/' > header.sam # output trimmed header
cat header.sam chr21_pairs.sam | samtools view -bh -o chr21_pairs.bam - &> /dev/null & # write BAM with new header
samtools index chr21_pairs.bam # create index file (.bai)
```

Note: Do not use the `reheader` option with `samtools` as the generated BAM file does not work with Manta.

TODO: Test with `sambamba` and/or CRAM format.

`sambamba view -o chr21.bam -f bam -F "proper_pair" -t 16 VCAP_dedup.realigned.bam 21`

**Run Manta**

```
export DATA_DIR=/hpc/cog_bioinf/ridder/users/akuzniar
source activate sv-callers
configManta.py --tumorBam=$DATA_DIR/chr21_pairs.bam --reference=$DATA_DIR/21.fasta --runDir=. # or --bam?
echo "./runWorkflow.py -m local -j 1" | qsub -cwd -N manta # use a single thread/job
watch --interval 10 qstat # monitor job status every 10s
```
Note: Program execution failed ([#85](https://github.com/Illumina/manta/issues/85)). Log files generated: `workflow.error.log.txt` (see below), `workflow.exitcode.txt` (1), `workflow.warning.log.txt` (empty)
```