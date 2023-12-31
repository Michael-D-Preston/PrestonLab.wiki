# Introduction

Compared to alpha diversity, beta diversity is considerably more simple. Beta diversity is a measure of community similarity (or difference) across multiple samples along a gradient. Beta diversity does this through ordination methods, which aim to represent the relationships between your samples in 2 or 3 dimensional space, compared to the vast multitude of dimensions that exist within the real world. For a much more in-depth conversation about ordination please read (or skim...) [Ordination Methods - an overview](https://ordination.okstate.edu/overview.htm). There are many methods used in ordination, principle coordinate analysis (PCoA), nonmetric multidimensional scaling (NMDS), and principle component analysis (PCA), but the main thing to know is ordination methods typically rely on some kind of distance matrix from which samples are calculated under and compared against. There are many different distance measurements some common ones used in biology such as jaccard, or bray-curtis, but we care about the [Aitchison's distance plotted by PCA](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5695134/). 

# PCA vs PCoA vs NMDS
The minutia of this is a bit hairy but put simply, PCA is a form of PCoA BUT PCA specifically uses Euclidean distances. PCoA/PCA differ from NMDS because PCoA/PCA use the raw dissimilarity values (calculated from the specific matrix used) whereas NMDS converts those dissimilatory values into ranks which are then compared against each other. (This is a grotesque oversimplification).

# Distances
Briefly, the Aitchison's distance is a pure Euclidian distance that has been calculated for data that has been clr transformed; therefore, the Aitchison's distance used with PCA (since we are using a Euclidian distance) fully addresses the compositionality of the sample. Aswell, the aitchisons distance does not decrease if additional taxa are observed, meaning there is [higher reproducibility across studies/primer sets](https://repository.library.noaa.gov/view/noaa/20157).
As quick comparisons bray-Curtis uses abundance data (very obviously wrong with compositional datasets), and Jaccard uses presence/absence data (poor choice for our sparse dataset)

# A quick note on Sparsity
With microbiome data, PCA plots tend to be a bit more stable than PCoA plots, especially with subsetted data (i.e. presence/absence of rare species doesn't change the results i.e. this method is also protected from the sparsity of our data).  

# Link

# citations

