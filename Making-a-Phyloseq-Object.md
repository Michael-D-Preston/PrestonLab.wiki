# Introduction
Whoot! You've successfully finished the DADA2 pipeline and your data is ready to be analyzed!... or is it? The big names in R metabarcoding data analysis use whats called phyloseq to analyze their data. Phyloseq is a nifty little class that conglomerates all your data into one object, count tables, taxonomy information, and metadata and all! When you're ready to start follow the link...


# A note on who needs this tutorial
At the end of the DADA2 tutorial we created a phyloseq object; therefore, this tutorial will not be so helpful? EXCEPT after coming out of the DADA2 pipeline you only have your taxonomy and count information in the phyloseq object. Go to the very end of this tutorial to see how to attach metadata.
If you didn't go through DADA2 and someone's handed you a count and taxonomy table you'll want to follow this tutorial in full. 

# A note on merging phyloseq objects 
This tutorial also shows you how to merge phyloseq objects. Say you had two samples that were analyzed in separate runs, normally you'd combine them in DADA2 as count tables using (mergeSequenceTables)[https://rdrr.io/bioc/dada2/man/mergeSequenceTables.html], but if you didn't run DADA2 yourself I show you how to combine two phyloseq objects here (you loose some taxonomy resolution using this method so if you have the option combine in DADA2.

# Link
[Making a phyloseq object](https://angusball.github.io/PrestonLab/Creating_a_Phyloseq_Object.html)
