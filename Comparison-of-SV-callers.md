|Name|Implementation|Parallelism|I/O formats (version)|
|----|--------------|-----------|---|
|Manta|C++/Python|SIMD, task ([pyFlow](https://github.com/Illumina/pyflow) with SGE)|BAM,CRAM / VCF
|DELLY|C++|threads ([OpenMP](http://www.openmp.org/))|BAM / BCF|
|LUMPY|C++|-|BAM / VCF|
|GRIDSS|Java/Python|SIMD, threads|BAM,CRAM / VCF|

Note: Tools installed via bioconda.

### References
https://computing.llnl.gov/tutorials/parallel_comp/

https://hpc.nih.gov/apps/#ngs

https://computing.llnl.gov/tutorials/parallel_comp/

[Intel's ThreadChecker](https://software.intel.com/en-us/articles/intel-thread-checker-documentation/)
