**My project plan**

**Background**

The northen Gulf Of Mexico is a marine region that experiences seasonally low levels of dissolved oxygen. The metabolic roles and symbiosis of bacterio plankton living near the sediment in these waters has been studied in the paper: _Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico “Dead Zone”_. In this project I wish to validate the activity of differnt bins by analyzing a subset of the data from the paper, and  do a further analysis into the expression data of respiratory genes to see if they match with their results.


**Aims**

The main aim of my project is to validate the metabolic activity analysis results the paper got to see that using a similar approach will also indicate active metabolism in all groups. I also wish to do a further deep dive into looking at the abundance of different organisms, or bins, in the sample to see if there exists some prior knowledge about the organisms which could be of use to get a better understanding of the ecosystem and adaptation of the bacteria living there.

Another important aim of my project is get both an understanding and some practical experience in using different bioinformatic tools for analyzing genomic data on a remote servercluster and to learn to face challenges that appear along the way. 

**Data handling**

The type of data that will be used is biological data and sequence data.

**Method**

To accomplish the aims I have set up the following analysis will be used:

| Step | Analysis | Software that will be used| Running time | input data format| output data format|
| - | ------------- | ------------- | ------------- | ------------- | ------------- | 
| 1 | Reads quality control    | FastQ  | ~15 min on Uppmax | fastq | HTML report|
| 2 | Assembly of metagenome   | Megahit  | ~ 6h Uppmax (2 cores) | fastq | fasta |
| 3 | Binning                  | Metabat  | < 30 min Uppmax (2 cores) | fasta | fasta|
| 4 | QC of assembly and bins  | CheckM  | ~ 2h (2 cores) | -------- | --------|
| 5 | Functional annotation | Prokka  | ~1h Uppmax (2 cores) | fasta | Annotations in GFF3 format and other standards-compliant output files|
| 6 | Basic phylogenetic placement to bins  | PhyloPhan  | ~6h Uppmax (2 cores) | genome file, multifasta file | Tree file (Newwisck format), PhyloXML file|
| 7 | Reads preprocessing | Trimmomatic  | N/A | -------- | --------|
| 8 | Mapping/Aligner  | BWA  | ~4-6h Uppmax (2 cores) | fasta/fast1 | Alignment in SAM format|
| 9 | Analysis of activity  | DESeq2  | N/A |  Alignment in SAM format, Annotation in GFF3 format | ------- |


The Assembly of metagenome, Phylogenetic placement and aligner are all steps that will take upwards of 6 hours each. Before running these analysis extra validation of the code has to be done, because of the cost of rerunning them.

**Limitations**

**Time frame**

The timeframe and my final deadlines for this project is below. I will however be in my intention to be 3 days in ahead of the deadlines below to have extra time for eventual reruns and mistakes. To ensure that there is enough time to do a complete analysis of the data the software's have to be done a few days before that.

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


