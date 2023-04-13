# Filtering raw read data
There are two main purposes of this step: 

1. Filter low quality parts of reads and remove the full read if it is too short.
2. Remove any traces of adapter or primer sequence that is found among the sequence data

There are numerous tools that can do this, but we have mainly used the following

## [Fastp](https://github.com/OpenGene/fastp)
Can be installed an an

- [Cutadapt](https://cutadapt.readthedocs.io/en/stable/index.html)
- [Trimmomatic](http://www.usadellab.org/cms/?page=trimmomatic)