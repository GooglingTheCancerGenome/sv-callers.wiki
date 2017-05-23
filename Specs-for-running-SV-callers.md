### Manta

### Delly

### Lumpy

### GRIDSS

Coordinate sorted SAM/BAM/CRAM files
Uses htsjdk as a SAM/BAM/CRAM/VCF parsing library. 
Version 1.3.4 and version 1.4 tested on same data set (and data exactly the same?)
Following dependencies: Java, R, BWA, (Bedtools)
Used 12 Threads. 
```
1.3.4: 
MaxVmem: 38 GB
Wallclock: 20 hrs
CPU time: 148 hrs
Total data output: 1 GB
```

1.4.0:
MaxVmem: 27 GB
Wallclock: 11 hrs
CPU time: 76 hrs
Total data output: 1 GB

Do not specify between 32-48 GB for memory. Use 50 GB.
Specify wall-clock time of 14 hours.

```
conda create --name sv-callers
source activate sv-callers
conda install manta delly lumpy-sv gridss
```

* manta (1.1.0-py27_0)
* delly (0.7.7-boost1.61_1)
* lumpy-sv (0.2.12-py27_3)
* gridss (1.3.4-py27_0)