The 30x down-sampled [BAM](ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/NA12878/NIST_NA12878_HG001_HiSeq_300x/RMNISTHS_30xdownsample.bam) file of the NA12878 GIAB pilot sample does not have a reference genome associated to it.

[This script](https://github.com/GooglingTheCancerGenome/sv-channels/blob/vcf2bedpe_fix/scripts/utils/create_reference_for_RMNISTHS_30xdownsample.sh) is used to create it.

The following steps are required to gather the necessary sequences:

1. Download the [FASTA](ftp://gsapubftp-anonymous@ftp.broadinstitute.org/bundle/b37/human_g1k_v37_decoy.fasta.gz) 
and [FAI](ftp://gsapubftp-anonymous@ftp.broadinstitute.org/bundle/b37/human_g1k_v37_decoy.fasta.fai.gz) files of the reference genome `human_g1k_v37_decoy`. Leave the password field blank to download from the FTP server;
2. Remove the sequences `NC_007605` and `hs37d5` from the human_g1k_v37_decoy genome with this [script](https://github.com/GooglingTheCancerGenome/sv-callers/blob/sandbox/scripts/remove_sequences_by_id.py), resulting in a file `human_g1k_v37_decoy_filtered.fasta`;
3. Keep only the chromosome names in the FASTA headers: `awk '{print $1}' human_g1k_v37_decoy_filtered.fasta > human_g1k_v37_decoy_filtered_short_header.fasta`
4. Download the NIST ERCC sequences in [FASTA](https://tsapps.nist.gov/srmext/certificates/documents/SRM2374_Sequence_v1.FASTA) format. The file is called `SRM2374_Sequence_v1.FASTA`.
5. seqtk is used to extract the sequence with header `080418_Consensus_Vector_Sequence_NIST_SEQUENCING_ASSEMBLY_noRestrict_rev` from the file `ercc_and_human_rRNA_and_tagdust.fa` as follows:
 
`wget https://raw.githubusercontent.com/Population-Transcriptomics/C1-CAGE-preview/master/ercc_and_human_rRNA_and_tagdust.fa`

`echo '080418_Consensus_Vector_Sequence_NIST_SEQUENCING_ASSEMBLY_noRestrict_rev' > seq.list`

`seqtk subseq -l 60 ercc_and_human_rRNA_and_tagdust.fa seq.list > 080418_Consensus_Vector_Sequence_NIST_SEQUENCING_ASSEMBLY_noRestrict_rev.fasta`
 
6. Concatenate the files `human_g1k_v37_decoy_filtered_short_header.fasta`, `SRM2374_Sequence_v1.FASTA` and `080418_Consensus_Vector_Sequence_NIST_SEQUENCING_ASSEMBLY_noRestrict_rev.fasta` into a single file named `b37_human_decoy_reference.dos.fasta`.
7. Convert the file to UNIX format: `dos2unix -n b37_human_decoy_reference.dos.fasta b37_human_decoy_reference.fasta`