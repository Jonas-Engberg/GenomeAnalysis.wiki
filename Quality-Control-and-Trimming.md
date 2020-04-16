# Quality Control and trimming

## Introduction

Before any analysis can take place it is necessary to evaluate the quality of the sequences to make sure that the raw data does not have any major quality issues. To do this assessment _FastQC_ was used on the available raw-data, `DNA_trimmed` and `RNA_untrimmed`. The RNA_untrimmed had low quality, thus trimming using _trimmomatic_ was done, and another QC using _FastQC_ on the trimmed RNA was performed to evaluate that the results had improved.

## Results
### Quality Control of RNA-untrimmed
Known Illumina adapters aswell as other low quality regions are present of low quality r 
### Quality Control of RNA-trimmed

## Discussion

## Code
### Quality control on raw data
`fastqc -f fastq -t 2 -o /home/joen8526/GenomeAnalysis/analyses/01_preprocessing/DNA /home/joen8526/GenomeAnalysis/raw_data/DNA_trimmed/*.fastq.gz
fastqc -f fastq -t 2 -o /home/joen8526/GenomeAnalysis/analyses/01_preprocessing/RNA /home/joen8526/GenomeAnalysis/raw_data/RNA_untrimmed/*.fastq.gz`

### Trimming RNA sequences
'trimmomatic PE -threads 2 -phred33 \
/home/joen8526/GenomeAnalysis/data/raw_data/RNA_untrimmed/SRR4342137.1.fastq.gz \
/home/joen8526/GenomeAnalysis/data/raw_data/RNA_untrimmed/SRR4342137.2.fastq.gz \
/home/joen8526/GenomeAnalysis/data/trimmed_data_2/SRR4342137_Paired_Forward.fastq.gz \
/home/joen8526/GenomeAnalysis/data/trimmed_data_2/SRR4342137_Unpaired_Forward.fastq.gz \
/home/joen8526/GenomeAnalysis/data/trimmed_data_2/SRR4342137_Paired_Reversed.fastq.gz \
/home/joen8526/GenomeAnalysis/data/trimmed_data_2/SRR4342137_Unpaired_Reversed.fastq.gz \
ILLUMINACLIP:$TRIMMOMATIC_HOME/adapters/TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:30 MINLEN:50

trimmomatic PE -threads 2 -phred33 \
/home/joen8526/GenomeAnalysis/data/raw_data/RNA_untrimmed/SRR4342139.1.fastq.gz \
/home/joen8526/GenomeAnalysis/data/raw_data/RNA_untrimmed/SRR4342139.2.fastq.gz \
/home/joen8526/GenomeAnalysis/data/trimmed_data_2/SRR4342139_Paired_Forward.fastq.gz \
/home/joen8526/GenomeAnalysis/data/trimmed_data_2/SRR4342139_Unpaired_Forward.fastq.gz \
/home/joen8526/GenomeAnalysis/data/trimmed_data_2/SRR4342139_Paired_Reversed.fastq.gz \
/home/joen8526/GenomeAnalysis/data/trimmed_data_2/SRR4342139_Unpaired_Reversed.fastq.gz \
ILLUMINACLIP:$TRIMMOMATIC_HOME/adapters/TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:30 MINLEN:50'

### Quality control on trimmed data
'fastqc -f fastq -t 2 -o /home/joen8526/GenomeAnalysis/analyses/01_preprocessing/RNA_trimmed_2 /home/joen8526/GenomeAnalysis/data/trimmed_data_2/*.fastq.gz'




