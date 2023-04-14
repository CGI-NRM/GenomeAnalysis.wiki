# Filtering raw read data
There are two main purposes of this step: 

1. Filter low quality parts of reads and remove the full read if it is too short.
2. Remove any traces of adapter or primer sequence that is found among the sequence data

There are numerous tools that can do this, but we have mainly used the following

## [Fastp](https://github.com/OpenGene/fastp)
Fast and convienient tool that can identify and filter adapters automatically.

### Example 1
Filter and create reports in both .json and .html for the pair-end reads input.1.fastq.gz and input.2.fastq.gz.

```
fastp --json output.json \ 
      --html output.html \
      --overrepresentation_analysis \
      --length_required 50 \ 
      --thread 10 \
      --in1 input.1.fastq.gz \
      --in2 input.2.fastq.gz \
      --out1 FilteredData/input.1.fastq.gz \
      --out2 FilteredData/input.2.fastq.gz
```

### On uppmax
Available as a module.
```shell
module load bioinfo-tools
module load fastp
```
Will generate QC-reports both on original sequence data and the filtered data, but will just write to standard out unless output is specified. Example below i storing QC-reports both as .json and .html. The former is probably best to retain as this can be imported and used as input to multiQC.  

```
for filename in *1.fq.gz
do 
read1=$filename 
read2="${read1/1.fq.gz/2.fq.gz}"
json="${read1/1.fq.gz/.json}"
html="${read1/1.fq.gz/.html}"
fastp --json $json \ 
      --html $html \
      --overrepresentation_analysis \
      --length_required 50 \ 
      --thread 10 \
      --in1 $read1 \
      --in2 $read2 \
      --out1 FilteredData/$read1 \
      --out2 FilteredData/$read2
done
```

## [Cutadapt](https://cutadapt.readthedocs.io/en/stable/index.html)
To be done

## [Trimmomatic](http://www.usadellab.org/cms/?page=trimmomatic)