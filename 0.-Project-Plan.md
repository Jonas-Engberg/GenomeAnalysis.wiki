# My project plan

## Background
The northen Gulf Of Mexico is a marine region that experiences seasonally low levels of dissolved oxygen. The metabolic roles and symbiosis of bacterio plankton living near the sediment in these waters has been studied in the paper: _Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico “Dead Zone”_. In this project I wish to validate the activity of different bins by analyzing a subset of the data from the paper, and  do a further analysis into the expression data of respiratory genes to see if they match with their results.

## My aims
The main aim of my project is to validate the metabolic activity analysis results the paper got to see that using a similar approach will also indicate active metabolism in all groups. I also wish to do a further deep dive into at what respiratory genes the different species/bins in the sample has and compare it against public databases to see if there exists some prior knowledge about the these genes and which what they say about their respiratory. I hope that this will be of use to get a better understanding of the ecosystem and adaptation of the bacteria living there.

Another important aim of my project is get both an understanding and some practical experience in using different bioinformatic tools for analyzing genomic data on a remote server cluster and to learn to face challenges that appear along the way. 

## Data structure
It will be of high priority to keep the data organized in different folders depending on where they came from to improve usability and avoid unnecessary confusion and mistakes and separate raw data from processes data. To do this I will keep the data FAIR (Finable, accessible, interoperable, and reusable.

The data we will mainly contain sequenced RNA and DNA sequences in _fasta_ and _fastq_ format. These have been sequences by Illumina sequencing to generate 100 gp, paried-end reads (180 bp insert size). These sequences have had their adaptors removed and been quality trimmed.

## Method
The main steps that will be done are:
* Binning
* Genome Assembly
* Analysis of activity
* Extra expression analysis of respiratory genes

### Reads quality control
I will start off by running the raw data through a reads quality control and evaluate the quality of the data using the FastQ software. It the data contains parts of low quality or adapters still present I want to be aware of that to be able to eventually remove them. 

### Reads preprocessing on the RNA  
After the quality has been assessed I will do reads preprocessing on the RNA. If the DNA had not had this step already done in our dataset, this would have been done for that too. This analysis will be done using the Trimmomatic software.

### Metagenome Assembly and evaluation
After the reads have been preprocessed the next step is to  assemble them into contigs. As we are trying to analyze a metagenomic Illumina reads the software I will use is Megahit. Megahit is suitable for exactly complex next generation sequencing metagenomic reads.

An assessment of the assembly will then be done using metaQUAST software. The assembly will most likely not be optimal this will help us evaluate which one might be the best choice to use and which ones to disregard. The metaQUAST is suitable for exactly metagenomic studies so that's why it is a good choice in this study.

### Binning and evaluation
The next big step is binning of the chosen contigs into start binning them on similarities like G/C content and frequency levels, which hopefully every bin will be an individual specie. For binning I will use Metabat, a software specifically designed for automatic metagenomic binning. Using CheckM I can determine the quality of the binning together with the estimate of the taxonomic assignment and see if there are contamination of genes. MetaQuast will also be used to evaluate how good the genome assembly is.

### Functional annotation
After binning I will annotate and predict what genetic elements the bins encode. I will be using the automatic annotation software Prokka to make this annotation feasible during the limited time I have during this course. Note that this software usually makes mistakes and a manual curated and annotated binning in complement to the automatic software is usually a better strategy.

### Phylogenetic placement to bins
The next step is to know what organisms we are working with. To do this the Phylophlan software will be used to generate phylogenetic tree-files to be able to classify the evolutionary relationship between species.

### Mapping/Aligner and  Expression analysis
To further analyze the data the reads will be aligned a reference to determine read coverage and account for differential expression, and more. The software I will use is BWA, just like the paper.

My next step will be running the expression analysis between the samples. The mapped data I will have will not contain multiple replicates from the difference sites, which means a statistically significant difference analysis in the expression is not possible, which could have been done with DESeq2. Therefore I will instead use the software python package Htseq, and make some comparison out of the Htseq-data.

### Extra expression analysis of respiratory genes
I will also do a deep dive and analyze the expression data of respiratory genes. This will be done by assessing the functional annotation and manually checking their expression analysis levels in the different species. I hope I can conclude what bins/species uses express what type of respiratory function.

The software that I will be using together with their approximate running time and data formats are listed below:

| Step | Analysis | Software that will be used| Running time (on Uppmax) | input data format| output data format|
| - | ------------- | ------------- | ------------- | ------------------ | ------------- | 
| 1 | Reads quality control    | FastQ  | ~15 min  | fastq | HTML report|
| 2 | Reads preprocessing on the RNA    | Trimmomatic | N/A | ----- |  --------- |
| 3 | Assembly of metagenome   | Megahit  | ~ 6h  (2 cores) | fastq | fasta |
| 4 | Assembly evaluation      | metaQUAST | ~ 45 min locally (2 cores) | fasta | report files |
| 5 | Binning                  | Metabat  | < 30 min  (2 cores) | fasta | fasta|
| 6 | Quality control of bins  | CheckM, metaQUAST  | ~ 2h, 45 min locally  | fasta | --------|
| 7 | Functional annotation | Prokka  | ~1h (2 cores) | fasta | Annotations in GFF3 format and other standards-compliant output files|
| 8 | Basic phylogenetic placement to bins  | PhyloPhan  | ~6h (2 cores) | genome file, multifasta file | Tree file (Newwick format), PhyloXML file|
| 9 | Mapping/Aligner  | BWA  | ~4-6h (2 cores) | fasta/fast1 | Alignment in SAM format|
| 10 | Analysis of activity  | Htseq  | N/A |  Alignment in SAM format | SAM format |

The Assembly of metagenome, Phylogenetic placement and aligner are all steps that will take upwards of 6 hours each. Before running these analysis extra validation of the code has to be done, because of the cost of rerunning them.

## Time frame
To make sure that the project will be done within the borders of this course timeline I have set up continuous deadlines that I have to restrict myself to, to not spend too much or too little time on each important step in this process. It will however be in my intention to be 3 days in ahead of the deadlines below to have extra time for eventual reruns and mistakes.

| Deadline | Analysis completed |
| -------- | ------------ |
| 17/4 | Metagenome assembly |
| 23/4 | Binning |
| 29/4 | Bin quality assessment + annotation |
| 5/5 | RNA Mapping |
| 8/5 | Phylogeny |
| 15/5 | Activity analysis of bins|
| 20/5 | Extra expression analysis of respiratory genes |
| 25/5 | Finalized GitHub |
