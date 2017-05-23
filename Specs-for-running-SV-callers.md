**Note:** The following descriptions are for calling structural variants on a Tumor-Normal sample with a single Tumor sample.

### Manta-1.1.0

### Delly

Accepts sorted and indexed bam file for every sample and the reference genome to identify split-reads.  Uncertain if supports CRAM. Delly performance improves (as found by Mark) when an exclusion list `.excl` is used which makes use of the `-x` flag to exclude all chromosomes except the ones that want to look at. Thus, exclude a single chromosome per each of the INS,DUP,INV,DEL Svs and two chromosomes unique pairwise for BND (translocations): so 25 chr (22 + X + Y + M) x 4 (INS,DUP,INV,DEL) + (25*24/2) (BND) = 100 + 300 = 400 scripts.   
Also need TSV file (tab separated values) to designate which are tumour and normal samples.  
Used 8 threads.  


```
module load vcfbcf/bcftools
module load vcfbcf/vcftools 
for m in `ls *.pre.bcf`; do n=${m/\.pre\.bcf/_pre_bcf\.vcf}; bcftools view $m > $n; done
vcf-concat *.vcf > ALL_SVs.vcf
```

### Lumpy

### GRIDSS-1.4.0

Accepts coordinate sorted SAM/BAM/CRAM files.  
Uses htsjdk as a SAM/BAM/CRAM/VCF parsing library.   
Version 1.3.4 and version 1.4 tested on same data set.  
Following dependencies: Java, R, BWA, (Bedtools I think optional).  
Used 12 Threads on the HPC. 

```
1.3.4: 
MaxVmem: 38 GB
Wallclock: 20 hrs
CPU time: 148 hrs
Total data output: 1 GB
```
```
1.4.0:
MaxVmem: 27 GB
Wallclock: 11 hrs
CPU time: 76 hrs
Total data output: 1 GB
```

Do not specify between 32-48 GB for memory. Use 50 GB.
Specify wall-clock time of 14 hours.

```

This script is a slightly modified version of the somatic.sh from    
https://github.com/PapenfussLab/gridss/blob/master/example/somatic.sh

work_dir=/PATH/TO/WORKING/DIRECTORY

NORMAL=/PATH/TO/NORMAL/SAMPLE
TUMOUR=/PATH/TO/TUMOUR/SAMPLE
REFERENCE=/PATH/TO/REFERENCE/GENOME

OUTPUT=PATH/TO/NAME/FOR/EXAMPLE/GRIDSS_somatic.sv.vcf
ASSEMBLY=${OUTPUT/.sv.vcf/.gridss.assembly.bam}
GRIDSS_JAR=PATH/TO/GRIDSS/JAR/FILE

if [[ ! -f "$NORMAL" ]] ; then
	echo "Missing $NORMAL input file."
	exit 1
fi
if [[ ! -f "$TUMOUR" ]] ; then
	echo "Missing $TUMOUR input file."
	exit 1
fi
if ! which bwa >/dev/null 2>&1 ; then
	echo "Missing bwa. Please add to PATH"
	exit 1
fi
if [[ ! -f "$REFERENCE" ]] ; then
	echo "Missing reference genome $REFERENCE. Update the REFERENCE variable in the shell script to your hg19 location"
	exit 1
fi
if [[ ! -f "$REFERENCE.bwt" ]] ; then
	echo "Missing bwa index for $REFERENCE. Could not find $REFERENCE.bwt. Create an index or symlink the index files to the expected file names."
	exit 1
fi
if [[ ! -f $GRIDSS_JAR ]] ; then
	echo "Missing $GRIDSS_JAR. Update the GRIDSS_JAR variable in the shell script to your location"
	exit 1
fi
if ! which java >/dev/null 2>&1 ; then
	echo "Missing java. Please add java 1.8 or later to PATH"
	exit 1
fi
JAVA_VERSION="$(java -version 2>&1 | head -1)"
if [[ ! "$JAVA_VERSION" =~ "\"1.8" ]] ; then
	echo "Detected $JAVA_VERSION. GRIDSS requires Java 1.8 or later."
	exit 1
fi

java -ea -Xmx31g \
	-Dgridss.defensiveGC=true \			
	-Dsamjdk.create_index=true \
	-Dsamjdk.use_async_io_read_samtools=true \
	-Dsamjdk.use_async_io_write_samtools=true \
	-Dsamjdk.use_async_io_write_tribble=true \
  	-Dsamjdk.compression_level=1 \	
	-cp $GRIDSS_JAR gridss.CallVariants \		
	TMP_DIR=/hpc/tmp \
	WORKER_THREADS=12 \			
	WORKING_DIR="$work_dir" \
	REFERENCE_SEQUENCE="$REFERENCE" \
  	INPUT="$NORMAL" \
  	INPUT="$TUMOUR" \
  	OUTPUT="$OUTPUT" \
	ASSEMBLY="$ASSEMBLY" \
	2>&1 | tee -a gridss.$HOSTNAME.$$.log
```