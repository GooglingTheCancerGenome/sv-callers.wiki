|Name|Implementation|Parallelism|I/O formats (version)|
|----|--------------|-----------|---|
|Manta|C++/Python|SIMD, task ([pyFlow](https://github.com/Illumina/pyflow) with SGE)|BAM,CRAM/VCF4.1
|DELLY|C++|threads ([OpenMP](http://www.openmp.org/))|BAM/BCF|
|LUMPY|C++|-|-|
|GRIDSS|Java/Python|SIMD, threads|-|

Note: Tools installed via bioconda.

### References
https://computing.llnl.gov/tutorials/parallel_comp/

https://hpc.nih.gov/apps/#ngs

https://computing.llnl.gov/tutorials/parallel_comp/

[Intel's ThreadChecker](https://software.intel.com/en-us/articles/intel-thread-checker-documentation/)
