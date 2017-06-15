|Name|Implementation|Parallelism|I/O formats (version)|
|----|--------------|-----------|---|
|Manta|Python/C++|SIMD, jobs/tasks (SGE using [pyFlow](https://github.com/Illumina/pyflow))|BAM,CRAM / VCF
|DELLY|C++|threads ([OpenMP](http://www.openmp.org/))|BAM / BCF|
|LUMPY|C++|-|BAM / VCF|
|GRIDSS|Python/Java|SIMD, threads|BAM,CRAM / VCF,BCF|


### Some useful links:

[CMake vs. Make](https://prateekvjoshi.com/2014/02/01/cmake-vs-make/)

https://computing.llnl.gov/tutorials/parallel_comp/

https://hpc.nih.gov/apps/#ngs

https://computing.llnl.gov/tutorials/parallel_comp/

https://info.hpc.sussex.ac.uk/hpc-guide

https://hpc.oit.uci.edu/

[SGE Quick Reference](https://hpc.oit.uci.edu/ge-quick-reference.pdf)

[SGE](http://bioinformatics.mdc-berlin.de/intro2UnixandSGE/sun_grid_engine_for_beginners/README.html)  tutorial for beginners

[Intel's ThreadChecker](https://software.intel.com/en-us/articles/intel-thread-checker-documentation/)