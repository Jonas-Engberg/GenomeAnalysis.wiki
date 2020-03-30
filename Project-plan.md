## **My project plan**

**Background**

The northen Gulf Of Mexico is a marine region that experiences seasonally low levels of dissolved oxygen. The metabolic roles and symbiosis of bacterio plankton living near the sediment in these waters has been studied in the paper: _Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico “Dead Zone”_. In this project I wish to validate the activity of different bins by analyzing a subset of the data from the paper, and  do a further analysis into the expression data of respiratory genes to see if they match with their results.

**Aims**

The main aim of my project is to validate the metabolic activity analysis results the paper got to see that using a similar approach will also indicate active metabolism in all groups. I also wish to do a further deep dive into looking at the abundance of different organisms, or bins, in the sample to see if there exists some prior knowledge about the organisms which could be of use to get a better understanding of the ecosystem and adaptation of the bacteria living there.

Another important aim of my project is get both an understanding and some practical experience in using different bioinformatic tools for analyzing genomic data on a remote servercluster and to learn to face challenges that appear along the way. 

**Data handling**

The data we will mainly handling sequenced RNA and DNA sequences in _fasta_ and _fastq_ format. These have been sequences by Illumina sequencing to generate 100 gp, paried-end reads (180 bp insert size). These sequences have had their adaptors removed and been quality trimmed.

The size is hard to judge at this moment as the size of the subsample of data is not yet available.

**Method**

The main steps that will be done are:
* Binning
* Genome Assembly
* Analysis of activity
* Extra expression analysis of respiratory genes

The softwares aproxomate running time and data formats are below:

| Step | Analysis | Software that will be used| Running time (on Uppmax) | input data format| output data format|
| - | ------------- | ------------- | ------------- | ------------------ | ------------- | 
| 1 | Reads quality control    | FastQ  | ~15 min  | fastq | HTML report|
| 2 | Reads preprocessing on the RNA    | Trimmomatic | N/A | ----- |  --------- |
| 3 | Assembly of metagenome   | Megahit  | ~ 6h  (2 cores) | fastq | fasta |
| 4 | Assembly evaluation      | metaQUAST | ~ 45 min locally (2 cores) | fasta | report files |
| 5 | Binning                  | Metabat  | < 30 min  (2 cores) | fasta | fasta|
| 6 | Quality control of bins  | CheckM, metaQUAST  | ~ 2h, 45 min locally  | fasta | --------|
| 7 | Functional annotation | Prokka  | ~1h (2 cores) | fasta | Annotations in GFF3 format and other standards-compliant output files|
| 8 | Basic phylogenetic placement to bins  | PhyloPhan  | ~6h (2 cores) | genome file, multifasta file | Tree file (Newwisck format), PhyloXML file|
| 9 | Mapping/Aligner  | BWA  | ~4-6h (2 cores) | fasta/fast1 | Alignment in SAM format|
| 10 | Analysis of activity  | DESeq2  | N/A |  Alignment in SAM format, Annotation in GFF3 format | ------- |

The Assembly of metagenome, Phylogenetic placement and aligner are all steps that will take upwards of 6 hours each. Before running these analysis extra validation of the code has to be done, because of the cost of rerunning them.

**Time frame**

To make sure that the project will be don within the boardees ofthis course timeline I have set up continuous deadlines that I have to restrict myself to, to not spend too much or too little time on each important step in this process. I will however be in my intention to be 3 days in ahead of the deadlines below to have extra time for eventual reruns and mistakes. To ensure that there is enough time to do a complete analysis of the data the software's have to be done a few days before that.

| Deadline | Analysis completed |
| -------- | ------------ |
| 17/4 | Metagenome assembly|
| 23/4 | Binning |
| 29/4 | Bin quality assessment + annotation |
| 5/5 | RNA Mapping |
| 8/5 | Phylogeny |
| 15/5 | Activity analysis of bins|
| 20/5 | Extra expression analysis of respiratory genes |
| 25/5 | Finalized GitHub |
