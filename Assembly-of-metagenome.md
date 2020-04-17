# Assembly of metagenome

## Introduction

## Method
The software that was used to create a metagenomic assembly fo the raw data was _Megahit_ as it is suitable for complex next generation sequencing meta-genomic reads, which is exactly what we are dealing with. It was run separately on the genomes collected from the sites D1 and D3. The full list of used code can be seen below

To evaluate the quality of the results that _megahit_ generated, a high quality assembly  quality assessment tool _MetaQUAST_, version 4.5.4 was used. This software was run on the assemblies from Megahit against the raw sequence data and generated plots and other report files used to quantify the assembly quality. 

## Results

The results from the assembly seem to show an overwhelming amount of the sequences were not alligned to any reference genome. 

![Figure 1: Contig reads support for Site D1](https://raw.githubusercontent.com/Jonas-Engberg/GenomeAnalysis/master/wiki_figures/03_assembly_evaluation/Site_D1/Contig_Reads_Support_D1.png)
_Figure 1: Contig reads support for Site D1_

![Figure 2: Contig reads support for Site D3](https://raw.githubusercontent.com/Jonas-Engberg/GenomeAnalysis/master/wiki_figures/03_assembly_evaluation/Site_D3/Contig_Reads_Support_D3.png)
_Figure 2: Contig reads support for Site D2_

## Discussion

## Code
### Assembly of genome

module load bioinfo-tools
module load megahit

megahit --k-min 65 --k-max 105 --k-step 10 --kmin-1pass -t 2 \
-1 /home/joen8526/GenomeAnalysis/data/raw_data/DNA_trimmed/SRR4342129_1.paired.trimmed.fastq.gz \
-2 /home/joen8526/GenomeAnalysis/data/raw_data/DNA_trimmed/SRR4342129_2.paired.trimmed.fastq.gz \
-o /home/joen8526/GenomeAnalysis/data/assembled_genome_data/Site_D1

megahit --k-min 65 --k-max 105 --k-step 10 --kmin-1pass -t 2 \
-1 /home/joen8526/GenomeAnalysis/data/raw_data/DNA_trimmed/SRR4342133_1.paired.trimmed.fastq.gz \
-2 /home/joen8526/GenomeAnalysis/data/raw_data/DNA_trimmed/SRR4342133_2.paired.trimmed.fastq.gz \
-o /home/joen8526/GenomeAnalysis/data/assembled_genome_data/Site_D3
`

### Evaluation of Assembly
`metaquast.py /home/joen8526/GenomeAnalysis/data/assembled_genome_data/Site_D1/final.contigs.fa \
-o /home/joen8526/GenomeAnalysis/analyses/03_assembly_evaluation/Site_D1 \
-t 2 \
-1 /home/joen8526/GenomeAnalysis/data/raw_data/DNA_trimmed/SRR4342129_1.paired.trimmed.fastq.gz \
-2 /home/joen8526/GenomeAnalysis/data/raw_data/DNA_trimmed/SRR4342129_2.paired.trimmed.fastq.gz

metaquast.py /home/joen8526/GenomeAnalysis/data/assembled_genome_data/Site_D3/final.contigs.fa \
-o /home/joen8526/GenomeAnalysis/analyses/03_assembly_evaluation/Site_D3 \
-t 2 \
-1 /home/joen8526/GenomeAnalysis/data/raw_data/DNA_trimmed/SRR4342133_1.paired.trimmed.fastq.gz \
-2 /home/joen8526/GenomeAnalysis/data/raw_data/DNA_trimmed/SRR4342133_2.paired.trimmed.fastq.gz`
