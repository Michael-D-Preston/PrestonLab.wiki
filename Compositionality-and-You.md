# Introduction
Hi, the statistical analysis of DNA, bioinformatics, is hard. This page is meant to be an introduction to the main overarching problems that cloud the analysis so that the specific problems with each type can be described without rehashing the same thing over and over again. 

# Next gen sequencing
Next generation sequencing (NGS) is great! It allows for massively parallel DNA sequencing; this means you can sequence many many different DNA sequences at the same time. These sequences can be of a specific section of DNA, or barcode, based on primers (Referred to as metabarcoding), or the sequences can be based on any random DNA floating around in the sample (Referred to as whole genome sequencing (WGS)). Metabarcoding is considerably cheaper (~42 dollars per sample) than WGS (~200 dollars per sample), and thus metabarcoding is commonly used despite the fact WGS can be used to generate very similar data to metabarcoding. Both these techniques are considered "short read". This means when we use these methods to sequence samples individual sequences tend to be 150-200 base pairs (bp's) in length, this means when the forward or reverse reads are combined we can get a read around 400 bps in length. The alternative to this is "long read" sequencing which can generate sequence lengths which are thousand+ bps long. Currently long read sequencing ahs a considerably higher error rate than short read sequencing 1-5% compared to 0.24-0.06% [per base](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10410870/#:~:text=One%20limitation%20of%20this%20technology,%25%20per%20base%20%5B4%5D.)

Irregardless, We are working with metabarcoding data which has its own set of challenges. 

# Primers and parables 
When we preform metabarcoding we've chosen specific primers to target specific regions of the genome. These regions are typically variable regions and the variable regions that are important are different depending on different species (fungal versus bacterial species) and taxonomic depth (did these species diverge thousands of years ago, ten years, or millions of years ago).

## Bacterial primers
Bacteria
