For cell line data, we already included in sv-callers the GiaB sample [NA12878/HG001](https://zenodo.org/record/3526703), defined [on the IGSR portal](https://www.internationalgenome.org/data-portal/sample/NA12878).

We want to include two additional samples:

1. [NA24385/HG002](https://www.coriell.org/0/Sections/Search/Sample_Detail.aspx?Ref=NA24385&Product=DNA) from GiaB 

2. The synthetic diploid sample CHM1_CHM13 derived from two [complete hydatidiform mole](https://www.sciencedirect.com/science/article/pii/S0888754301966765?via%3Dihub) (CHM) cell lines: [CHM1](https://genome.cshlp.org/content/24/12/2066.full) and CHM13

## NA24385/HG002
### BAM files
* **[chosen: longer reads]** HG002 2x250 bp paired end reads mapped on the [hs37d5](ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/technical/reference/phase2_reference_assembly_sequence/hs37d5.fa.gz) reference sequence. This is the BAM file that is used in the HiFi (PacBio CCS reads) [publication](https://www.nature.com/articles/s41587-019-0217-9).
  - [BAM](ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/NIST_Illumina_2x250bps/novoalign_bams/HG002.hs37d5.2x250.bam)
  - [BAI](ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/NIST_Illumina_2x250bps/novoalign_bams/HG002.hs37d5.2x250.bam.bai)
  - [README](ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/NIST_Illumina_2x250bps/novoalign_bams/README_update_feb2019)
* HG002 2x148 bp paired end reads ([README](ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/NIST_HiSeq_HG002_Homogeneity-10953946/README_NIST_Illumina_pairedend_HG002.txt)) mapped on the [hs37d5](ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/technical/reference/phase2_reference_assembly_sequence/hs37d5.fa.gz) reference sequence. This is the BAM file that is used in the [Cameron2019](https://www.nature.com/articles/s41467-019-11146-4) benchmark (Methods, section "Cell line evaluation").
  - [BAM](ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/NIST_HiSeq_HG002_Homogeneity-10953946/NHGRI_Illumina300X_AJtrio_novoalign_bams/HG002.hs37d5.60x.1.bam)
  - [BAI](ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/NIST_HiSeq_HG002_Homogeneity-10953946/NHGRI_Illumina300X_AJtrio_novoalign_bams/HG002.hs37d5.60x.1.bam.bai)
  - [README](ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/NIST_HiSeq_HG002_Homogeneity-10953946/NHGRI_Illumina300X_AJtrio_novoalign_bams/README_NHGRI_Novoalign_bams)

_AK: check with the GIAB/NCBI SRA team how to refer to the BAM file (if at all possible) or (indirectly) via FASTQ files as required in our PeerJ paper for the NA12878 sample ([ENA:SRX1049768](https://identifiers.org/ena.embl/SRX1049768)-[SRX1049855](https://identifiers.org/ena.embl/SRX1049855); [BioProject:PRJNA200694](https://www.ncbi.nlm.nih.gov/bioproject/?term=PRJNA200694))._


### Truth sets:
* [HG002_SVs_Tier1_v0.6](ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/analysis/NIST_SVs_Integration_v0.6/HG002_SVs_Tier1_v0.6.vcf.gz). This is the truth set used in the [Cameron2019](https://www.nature.com/articles/s41467-019-11146-4) benchmark.
* **[chosen]** [nstd167](https://ftp.ncbi.nlm.nih.gov/pub/dbVar/data/Homo_sapiens/by_study/vcf/nstd167.GRCh37.variant_call.vcf.gz), on [dbVar](https://www.ncbi.nlm.nih.gov/sites/dbvarapp/studies/nstd167/). This is the most recent truth set derived from the [PacBio CCS reads](https://www.nature.com/articles/s41587-019-0217-9). Note: Both datasets contain INS and DEL.
[Here](https://www.nature.com/articles/s41587-019-0217-9/figures/3) the two truth sets are compared: 4051 DELs in common, 98 unique to nstd167, 119 unique to HG002_SVs_Tier1_v0.6

## CHM1_CHM13
### BAM files
Two BAM files from the study are available at the [ENA Project PRJEB13208](https://www.ebi.ac.uk/ena/data/view/PRJEB13208). For these BAM files, the GRCh37 reference genome was used. See section "Calling SNPs and short indels from Illumina data" of the [publication](https://www.nature.com/articles/s41592-018-0054-7). There are two sequencing libraries: CHM1_CHM13_2 ([ERR1341796](https://www.ebi.ac.uk/ena/data/view/ERR1341796)) and CHM1_CHM13_3 ([ERR1341793](https://www.ebi.ac.uk/ena/data/view/ERR1341793))
  - **[chosen: higher coverage and base quality]** CHM1_CHM13_2: [BAM](ftp://ftp.sra.ebi.ac.uk/vol1/run/ERR134/ERR1341796/CHM1_CHM13_2.bam) and [BAI](ftp://ftp.sra.ebi.ac.uk/vol1/run/ERR134/ERR1341796/CHM1_CHM13_2.bam.bai)
  - CHM1_CHM13_3: [BAM](ftp://ftp.sra.ebi.ac.uk/vol1/run/ERR134/ERR1341793/CHM1_CHM13_3.bam) and [BAI](ftp://ftp.sra.ebi.ac.uk/vol1/run/ERR134/ERR1341793/CHM1_CHM13_3.bam.bai)

AK: use _ENA:experiment_accession_ instead of _run_accession_ (e.g. https://identifiers.org/ena.embl:ERX1413368).

[Homo_sapiens_assembly19](http://www.broadinstitute.org/ftp/pub/seq/references/Homo_sapiens_assembly19.fasta) available at the Broad Institute is the reference genome used in both BAM files.

### Truth sets
* **[chosen]** [nstd137](https://www.ncbi.nlm.nih.gov/dbvar/studies/nstd137/) relative to [GRCh37](ftp://ftp.ncbi.nlm.nih.gov/pub/dbVar/data/Homo_sapiens/by_study/vcf/nstd137.GRCh37.variant_call.vcf.gz) and to [GRCh38](ftp://ftp.ncbi.nlm.nih.gov/pub/dbVar/data/Homo_sapiens/by_study/vcf/nstd137.GRCh38.variant_call.vcf.gz) published [here](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5411763/). [This](http://eichlerlab.gs.washington.edu/publications/Huddleston2016/structural_variants/CHM1_CHM13_pseudodiploid_SVs.vcf.gz) is the CHM1_CHM13 truth set relative to the GRCh38 reference genome that is used in the [Cameron2019](https://www.nature.com/articles/s41467-019-11146-4) benchmark.

[test](files/testdata/CHM1_CHM13_2_metrics/CHM1_CHM13_2_metrics.insert_size_histogram.pdf "Test")