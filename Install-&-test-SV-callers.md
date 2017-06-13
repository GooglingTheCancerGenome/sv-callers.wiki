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

**Data set**:
* prostate cancer Illumina data
* DATA_DIR: `/hpc/cog_bioinf/ridder/users/akuzniar`
* original files: `VCAP_dedup.realigned.bam`, `Homo_sapiens.GRCh37.GATK.illumina.fasta` (TODO: test CRAM)
* processed files using [samtools](http://www.htslib.org/) and [seqretsplit](http://emboss.sourceforge.net/docs/emboss_tutorial/node2.html#SECTION00212000000000000000) (only chr.21 selected)

```
samtools view VCAP_dedup.realigned.bam -f 2 -o chr21_pairs.sam 21 # output proper read pairs in (header-less) SAM
samtools view -H VCAP_dedup.realigned.bam | perl -lne 'print if /\@HD|SN:21|\@PG/' > header.sam # output trimmed header
cat header.sam chr21_pairs.sam | samtools view -bh -o chr21_pairs.bam - &> /dev/null &
samtools index chr21_pairs.bam # create index file (.bai)
```

Note: Do not use the `reheader` option with `samtools` as the generated BAM output does not work with Manta.

```
seqretsplit -sequence Homo_sapiens.GRCh37.GATK.illumina.fasta # split the genome: one file per chromosome
samtools faidx 21.fasta # create index file (.fai)
```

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
[2017-05-30T15:17:44.824054] [n0063.compute.hpc] [44980_1] [TaskManager] [ERROR] Failed to complete command task: 'getAlignmentStats_generateStats_000' launched from master workflow, error code: 1, command: '/home/cog/akuzniar/miniconda2/envs/sv-callers/share/manta-1.1.0-0/libexec/GetAlignmentStats --output-file /home/cog/akuzniar/scripts/manta/workspace/alignmentStats.xml.tmpdir/alignmentStats.xml.000.xml --align-file /hpc/cog_bioinf/ridder/users/akuzniar/chr21_hdr.bam'
...
[2017-05-30T15:17:50.795652] [n0063.compute.hpc] [44980_1] [WorkflowRunner] [ERROR] [2017-05-30T15:17:44.785147] [n0063.compute.hpc] [44980_1] [getAlignmentStats_generateStats_000] compiler:	g++-4.9.3
```

DEBUG: Show some stats using `samtools flagstat chr21_hdr.bam`

```
[bam_flagstat_core] Truncated file? Continue anyway.
0 + 0 in total (QC-passed reads + QC-failed reads)
0 + 0 secondary
0 + 0 supplementary
0 + 0 duplicates
0 + 0 mapped (N/A : N/A)
0 + 0 paired in sequencing
0 + 0 read1
0 + 0 read2
0 + 0 properly paired (N/A : N/A)
0 + 0 with itself and mate mapped
0 + 0 singletons (N/A : N/A)
0 + 0 with mate mapped to a different chr
0 + 0 with mate mapped to a different chr (mapQ>=5)
```