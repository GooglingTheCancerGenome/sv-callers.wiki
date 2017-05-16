### Install [conda](https://conda.io/docs/install/quick.html) on Linux
```
wget https://repo.continuum.io/miniconda/Miniconda2-latest-Linux-x86_64.sh
bash Miniconda2-latest-Linux-x86_64.sh
conda upgrade conda
```

### Set up [bioconda](https://bioconda.github.io) channels
```
conda config --add channels conda-forge
conda config --add channels defaults
conda config --add channels r
conda config --add channels bioconda
```

### Install the tools into newly created `sv-callers` environment.
```
conda create --name sv-callers
source activate sv-callers
conda install manta delly lumpy-sv gridss
```

* manta (1.1.0-py27_0)
* delly (0.7.7-boost1.61_1)
* lumpy-sv (0.2.12-py27_3)
* gridss (1.3.4-py27_0)