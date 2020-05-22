# Background

Binning is the process of grouping contigs into bins based on similarities such as G/C content and frequency levels. These bins will then be assigned an operational taxonomic unit (OTU)

# Method
For the binning the tool Metabat was used. Metabat is a tool for reconstructing single genomes in metagenomic studies. Metabat integrates empirical probabilistic distances of genome abundance. Metabat was run on the contigs gotten from the genome assembly. 

To evaluate the binning CheckM was used. CheckM is a tool designed for assessing quality of genomes and gives statistics and estimation of completeness and contamination of genomes or bins. With this information manual filtering can be used to remove bins with low completeness and high contamination.

# Results
Table 1: Binning evaluation results
| Bin number	| Marker lineage	 | Completeness	| 	Contamination	| 
| ------------- |          -----------| ---------------| ----------------------|
| Bin 1		|p__Cyanobacteria	|	27.76		|	0.03		|
| Bin 2		|	k_bacteria	|	94.36			|	3.56		|
| Bin 3		|o__Actinomycetales	|	73.89		|	1.13		|
| Bin 4		|	k_bacteria	|	87.93            		|	39.09  		|
| Bin 5		|	k_bacteria	|	77.37 			|	2.50		|
| Bin 6		|p__Actinobacteria	|	62.28		|	0.63		|
| Bin 7		|	k_bacteria	|	48.76        		|	0.84		|
| Bin 8	          |f__Rhodobacteraceae|	 56.94 		|	1.16		|
| Bin 9	|c__Gammaproteobacteria	|	95.78 		|	1.05		|
| Bin 10	|	 k__Archaea	|	14.02		|	0.00		|
| Bin 11	|	k_bacteria	|	76.53		|	0.00		|
| Bin 12	|	k_Archaea 	|	74.45 		|	47.68		|
| Bin 13	|	k_bacteria	|	12.88		|	0.00		|
| Bin 14	|p__Euryarchaeota	|	71.60		|	1.60		|
| Bin 15	|	k_bacteria	|	81.90		|	21.99		|
| Bin 16	|	k_bacteria	|	97.63   	|	1.15		|
| Bin 17	|	root (UID1)	|	0.00		|	0.00		|
| Bin 18	|	root (UID1) 	|	 100.00	|	206.78		|
| Bin 19|c__Gammaproteobacteria	|	52.44		|	0.53		|
| Bin 20	|	k__Archaea	|	69.34		|	53.41		|
| Bin 21	|	root (UID1)	|	100.00		|	804.67		|
| Bin 22	|	k_bacteria	|	80.67		|	2.56		|
| Bin 23	|	k_bacteria	|	55.75            	|	1.38		|
| Bin 24	|	k_bacteria	|	82.42 		|	0.00		|
| Bin 25	|	k_bacteria	|	76.80          	|	44.78		|
| Bin 26	|	k_bacteria	|	37.08		|	2.56		|

From the table we can see that most of the bins correspond to bacterial genomes, while a few are for Archea and even one corresponding to Euryarchaeota. 

The bins with <60% completeness ( bins 1,7,8,10,13,17,19,23 and 26) and the bins with >10% contamination (bins 4,12,15,18,20,21 and 25) were manually disregarded from the next step, reads count htseq, as I evaluated them to be too bad to have any real intresting data in them. This only left the following bins to be counted: (bins 2,3,5,6,9,11,14,16,22 and 24).

# Scripts
The scripts used for binning can be found [here](https://github.com/Jonas-Engberg/GenomeAnalysis/blob/master/code/4_Binning.sh)

The scripts used for binning evaluation can be found [here](https://github.com/Jonas-Engberg/GenomeAnalysis/blob/master/code/5_Binning_eval_checkM)

The optional parameter used in CheckM are the following: 
* `-x fa`: to specify the input files are in a .fa format and,
* `-t 4` to enable 4-threaded running.

