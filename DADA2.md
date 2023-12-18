# Introduction
So ready to start the DADA2 pipeline? Well I'll present our labs process; however, no one can tell you how to something better than the people who made the product. I'll be going through everything in detail; however, the writers of this packages also have tutorials on the [DADA2 page](https://benjjneb.github.io/dada2/index.html)(the intro tutorial, ITS specific tutorial, BIG data, pooling samples, ect).

# Overview of process
Once you download your data off of genome Quebec or (insert other sequencing facility here) it can be in two forms, multiplexed or demultiplex, you'll need the demultiplexed data. 

## A quick note on demultiplexing
Sometimes your samples are "multiplexed," you can imagine this as a different kind of zip folder around your files. MOST companies will demultiplex your samples for you before giving them to you which is what genome Quebec does so you don't have to worry about demultiplexing! If your samples are multiplexed than there are a variety of programs happy to demultiplex your samples for you, but how do you tell if your samples are demultiplexed? If you have a couple files for each sample you sent off your data is most likely demultiplexed. If you have one massive file that contains all your sample data, your data is likely multiplexed.

## Oh the files you'll see! 
Genome Quebec gives you 4 files per sample. these files more or less follow the format samplename_I1.fastq.gz, samplename_I2.fastq.gz, samplename_R1.fastq.gz, and samplename_R2.fastq.gz. Files with a 1 mean they are the forward read. Files with a 2 mean they are the reverse read. I refers to an index sample (these are necessary for the multiplexing processes but we don't necessarily care about them). R refers to the reads. These files contain the actual sequencing data you care about.  

## Starting the pipeline
First you'll bring your samples into R and sort them into the forward and reverse reads per sample. Then you have to remove any reads with ambiguous bases (i.e. N's) this is because DADA2 specifically can't processes reads with N's. DADA2 also wants you to remove all the primers from your reads 

### Why remove primers?
Depending on where you send your samples they may or may not have the primers in your reads removed already (genome Quebec removed the primers in the first ITS data set I processed but ALWAYS check). Having primers floating around will make it harder to analyze your data. Since all the sequences will have the exact same code at the start that makes it harder when trying to assign taxonomy. PLUS usually the first couple base pairs (bp) in the read will have poor quality so removing the primers also conveniently removes these bases. PS. with 16S reads you can just remove the primers in the "forward" direction of the read i.e. if the primer length is 10, you need to remove the first 10 base pairs from the forward and reverse reads and then everything is fine. BUT if you work with ITS data you have to worry about really short ITS sequences. See Illumina MiSeq will sequence the first 200-250 bps of your sample, if you work with 16S data there is no way that this covers the entire 16S region, but with ITS data it can. (some fungal species have ITS2 regions between [160-390 bp](https://pubmed.ncbi.nlm.nih.gov/32298321/). Therefore you must check and remove primers in to opposite direction of your read (i.e. if you are looking at the forward read you must remove the reverse read primer).  

## back to the pipeline and looking at reads
After you're sure you've removed all the primers you can take a look at the quality of the reads. Read quality has a couple different attributes, Firstly read length, the longer the better! and secondly read quality score. Quality score is a metric of how likely each base pair is correct. The higher the better! This scale is also logarithmic sorta. So a read quality of 10 means a wrong base is reported 10% of the time, but a quality of 20 means a wrong base is reported 1% of the time and so on. Check out [me!](https://www.drive5.com/usearch/manual/exp_errs.html). You'll see what some examples of read plots look like in the tutorial.

## filtering the reads
Since alot of the reads suck we have to filter them. There are quite a few ways to do this and exactly how depends on your barcode/endgoal. When filtering we want to remove the reads that are just horrid e.g. quality score = 2, contains N's ect. Then we are going to remove reads with too much sequencing error but aren't implicitly bad. This is done by determining the maximum amount of bp errors that can occur per sequence. This is actually [more accurate](https://academic.oup.com/bioinformatics/article/31/21/3476/194979?login=false) then just removing bases with low quality scores. Its recommended you remove bases with an expected error rate of 2 or more bases, but in the reverse read (which generally is of a worse quality than the forward read) its publishable to go up to an expected error of 5. You may also want to cut your sequences to certain lengths; however, do NOT do this for ITS sequences 9as they are different lengths), and you may want too be careful, cut too far and there wont be any overlap between the forward and reverse reads!





And when you're ready you can use the true script with the correct code when running on the UNBC HPC 

