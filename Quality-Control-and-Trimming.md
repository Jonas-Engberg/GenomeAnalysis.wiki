# Quality Control and trimming

## Introduction

Before any analysis can take place it is nessecary to evaluate the quality of the sequeces to make sure that the raw data does not have any major quality issues. To do this assessment _FastQC_ was used on the available raw-data, `DNA_trimmed` and `RNA_untrimmed`.

## Code
### Quality control on raw data
`fastqc -f fastq -t 2 -o /home/joen8526/GenomeAnalysis/analyses/01_preprocessing/DNA /home/joen8526/GenomeAnalysis/raw_data/DNA_trimmed/*.fastq.gz
fastqc -f fastq -t 2 -o /home/joen8526/GenomeAnalysis/analyses/01_preprocessing/RNA /home/joen8526/GenomeAnalysis/raw_data/RNA_untrimmed/*.fastq.gz`

### Trimming RNA sequences


#### Quality control on trimmed data
'fastqc -f fastq -t 2 -o /home/joen8526/GenomeAnalysis/analyses/01_preprocessing/RNA_trimmed_2 /home/joen8526/GenomeAnalysis/data/trimmed_data_2/*.fastq.gz'




