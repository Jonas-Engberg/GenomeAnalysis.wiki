# Background
Genome annotation is the process of taking the raw DNA sequences and adding layers of analysis and interpretation to gain biological information. It  consists of two types of annotation, functional annotation and structural annotation. Structural annotation is the process of identifying where the location of coding regions of interest are located in the genome. Functional annotation tries to attach biological information to the genome, such as biological function.

# Method

Prokka is a genome annotation software designed for handling prokaryotic genomes, and performs both structural and functional annotations. As bins 10, 12 ,14 and 20 were consisted of Archea and not bacterial sequences these the `--kingdom Archaea` parameter was added to the prokka command for them, to override the default bacterial annotation.

# Results

# Scripts
The full scrip used can be found [here](https://github.com/Jonas-Engberg/GenomeAnalysis/blob/master/code/6_Annotation_prokka.sh)

The optional parameters used were
* -`-force` to enable overwrite to overwrite previous faulty/failed runs.
* `--prefix` to have a different names instead of the default ‘’
* `--addgenes` to get extra gene features for each CDS feature.
* `--kingdom Archaea `was specified for the bins containing Archaea, and none was specified for the bacteria as the default is bacteria.
