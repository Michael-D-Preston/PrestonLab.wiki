# Introduction
So you've logged into the HPC, you've transferred your data into the HPC, and now you're in R, ready to start the DADA2 pipeline! Well I'll present our labs process; however, no one can tell you how to something better than the people who made the product. Before starting here it's probably worth it to go to the [DADA2 page](https://benjjneb.github.io/dada2/index.html) and read all their tutorials (the tutorial, ITS specific tutorial, BIG data, pooling samples, ect).

# A quick note on demultiplexing
Sometimes your samples are "multiplexed," you can imagine this as a different kind of zip folder around your files. MOST companies will demultiplex your samples for you before giving them to you which is what genome Quebec does so you don't have to worry about demultiplexing! If your samples are multiplexed than there are a variety of programs happy to demultiplex your samples for you, but how do you tell if your samples are demultiplexed? If you have a file or two for each sample you sent off your data is most likely demultiplexed. If you have one massive file that contains all your sample data, your data is likely multiplexed.

#  Barcoding the ITS region
If you're barcoding fungi and using the ITS region there are some extra considerations you care about when performing the DADA2 pipeline. The primary problem with the ITS region is that the ITS region changes length based on species. As an alternative example the 16S region should pretty much be the same across all bacteria, but the ITS region can have dramatically different lengths. This means that sometimes you will have complete overlap of your primers! i.e your forward read sequence goes so far the reverse primer sequence is caught in the forward read! This means we can't shorten our sequences to a set length AND we have to make sure our reads don't extend outside of the ITS region (past the primers). 
If you'd like some practice I'll include this test script where I process but a single sample on my home computer so you can get used to the code 

And when you're ready you can use the true script with the correct code when running on the UNBC HPC 

