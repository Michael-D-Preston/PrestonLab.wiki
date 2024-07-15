# Introduction
Because of the unique characteristics of microbiome datasets determining differential abundance is SUPER hard, and honestly a bit untrust worthy... Science has not decided on the best way to perform differential abundance on microbiome datasets yet so be very careful with analyzing these results. Right now the best solution I think is ANCOM-BC-2 (the 2 is specific), however, new research is being published every day on this topic so be very cognizant.  

# reading list

**Read me for comparison of methods (Note these papers are out of date, for example they don't include ANCOM-BC-2):**

[Microbiome differential abundance methods produce different results across 38 datasets](https://www.nature.com/articles/s41467-022-28034-z)

[The accuracy of absolute differential abundance analysis from relative count data](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1010284)

**Read me for ALDEx2:**

[ALDEx2: Unifying the analysis of high-throughput sequencing datasets: characterizing RNA-seq, 16S rRNA gene sequencing and selective growth experiments by compositional data analysis](https://microbiomejournal.biomedcentral.com/articles/10.1186/2049-2618-2-15)

This is useful when trying to interpret ALDEx2 (It explains bland altman, volcano and effect plots) : [Displaying Variation in Large Datasets: Plotting a Visual Summary of Effect Sizes](https://www.tandfonline.com/doi/full/10.1080/10618600.2015.1131161)

**Read me for ANCOM-BC:**

[ANCOM-BC: Analysis of compositions of microbiomes with bias correction](https://www.nature.com/articles/s41467-020-17041-7)

[ANCON-BC part 2: Analysis of microbial compositions: a review of normalization and differential abundance analysis](https://www.nature.com/articles/s41522-020-00160-w)

[ANCOM-BC-2, read me](https://www.nature.com/articles/s41592-023-02092-7)

# ANCOM-BC-2

So what's ANCOM-BC-2's deal? 

 - Multiple comparisons!! This may not sound like a big deal but this is the first program I've encountered that promises it'll do all the comparisons you care about rather than just having a reference taxon and you have to fiddle around with it

# Link

[ANCOM-BC-2]

[Aldex2, valid to use, but use ANCOM-BC-2](https://Michael-D-Preston.github.io/PrestonLab/Aldex%20notebook.nb.html)