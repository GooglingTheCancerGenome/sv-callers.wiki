|Name|Implementation|Parallelism|I/O formats (version)|
|----|--------------|-----------|---|
|[Manta](https://github.com/Illumina/manta)|Python/C++|SIMD, jobs/tasks (SGE using [pyFlow](https://github.com/Illumina/pyflow))|BAM,CRAM / VCF
|[DELLY](https://github.com/dellytools/delly)|C++|threads ([OpenMP](http://www.openmp.org/))|BAM / BCF|
|[LUMPY](https://github.com/arq5x/lumpy-sv)|C++|-|BAM / VCF|
|[GRIDSS](https://github.com/PapenfussLab/gridss)|Python/Java|SIMD, threads|BAM,CRAM / VCF,BCF|


### Some useful links:

[CMake vs. Make](https://prateekvjoshi.com/2014/02/01/cmake-vs-make/)

[Autotools](http://markuskimius.wikidot.com/programming:tut:autotools:1)

[Application-level CPU profiling](http://gernotklingler.com/blog/gprof-valgrind-gperftools-evaluation-tools-application-level-cpu-profiling-linux/)

https://computing.llnl.gov/tutorials/parallel_comp/

https://hpc.nih.gov/apps/#ngs

https://computing.llnl.gov/tutorials/parallel_comp/

https://info.hpc.sussex.ac.uk/hpc-guide

https://hpc.oit.uci.edu/

[SGE Quick Reference](https://hpc.oit.uci.edu/ge-quick-reference.pdf)

[SGE](http://bioinformatics.mdc-berlin.de/intro2UnixandSGE/sun_grid_engine_for_beginners/README.html)  tutorial for beginners

[Intel's ThreadChecker](https://software.intel.com/en-us/articles/intel-thread-checker-documentation/)