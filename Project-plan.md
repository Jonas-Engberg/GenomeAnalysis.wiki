**My project plan**

**Background**

**Aims**

The main aim of my project is get both an understanding and some practical experience in using different bioinformatic tools for analyzing genomic data. This will be done by studying the different metabolic roles that uncultivated bacterioplancton species have in the northern Gulf of Mexico. 

After this project has ended I want to be able to know ____

**Data handling**

The type of data that will be used is biological data and sequence data.

**Method**

To accomplish the aims I have set up the following analysis will be used:

| Step | Analysis  | Software that will be used| Running time | input data format| output data format|
| - | ------------- | ------------- | ------------- | ------------- | ------------- | 
| 1 | Reads quality control    | FastQ  | ~15 min on Uppmax | fastq | HTML report|
| 2 | Assembly of metagenome   | Megahit  | ~ 6h Uppmax (2 cores) | fastq | fasta |
| 3 | Binning                  | Metabat  | < 30 min Uppmax (2 cores) | fasta | fasta|
| 4 | QC of assembly and bins  | -------  | --------- | -------- | --------|
| 5 | Functional annotation | Prokka  | ~1h Uppmax (2 cores) | fasta | Annotations in GFF3 format and other standards-compliant output files|
| 6 | Basic phylogenetic placement to bins  | PhyloPhan  | ~6h Uppmax (2 cores) | genome file, multifasta file | Tree file (Newwisck format), PhyloXML file|
| 7 | Reads preprocessing | Trimmomatic  | N/A | -------- | --------|
| 8 | Mapping/Aligner  | BWA  | ~4-6h Uppmax (2 cores) | fasta/fast1 | Alignment in SAM format|
| 9 | Analysis of activity  | DESeq2  | N/A |  Alignment in SAM format, Annotation in GFF3 format | --------|

**Limitations**

**Time frame**
| Day | Analysis completed |
| -------- | ------------ |
| 17/4 | Metagenome assembly|
| 23/4 | Binning |
| 29/4 | Bin quality assessment + annotation |
| 5/5 | RNA Mapping |
| 8/5 | Phylogeny |
| 20/5 | Activity analysis|
| 25/5 | Finalized GitHub |


