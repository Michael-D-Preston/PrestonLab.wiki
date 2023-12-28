By Angus Ball

# Introduction
*vinyl scratch sound*

YOURE NOW LISTENING TO

*car crash sound*

102.3

*elephant sound*

REAL ALPHA DIVERSITY FM

*explosion*

WHERE WE PLAY NOTHING BUT DIVERSITY, DIVERSITY, AND MORE DIVERSITY

*glass shattering sound*

*police siren*

THIS AINT YOUR GRANNYS STATISTICAL ANALYSIS

*Shannon entropy by Shannon 1948 starts playing*

(PS, this is actually really funny if you've just spent the last hour+ reading papers of the minutiae of alpha diversity metrics)

# Introduction 

Alpha diversity is a method used to aggregate ecological richness (# of taxonomic groups) and evenness (relative abundance of taxonomic groups) to describe an environment. Unfortunately, alpha diversity measurements are complex from the choice of which alpha diversity metrics to use (Shannon versus Inverse Simpsons ect) to once again... the problems with compositionality. 

Specifically, "the library sizes (i.e. number of reads) can dominate the biology in determining the result of the diversity [analysis"](https://www.frontiersin.org/articles/10.3389/fmicb.2019.02407/full). Aswell, common diversity metrics (such as shannon's) assumes the diversity metric is calculated using the entire population, which, for microbiome data where rare species are so often lost, is simply not true. 

# DivNet
Personally I've found the package DivNet as the best package to address at least some of these issues, and, with 52 citations on web of science since its release in 2020 in papers from Nature to Frontiers in Microbiology, I'm not the only one. 

Amy Willis is the lead for this kind of research and thus you should probably give her papers a read:
[Rarefaction, Alpha Diversity, and Statistics](https://www.frontiersin.org/articles/10.3389/fmicb.2019.02407/full)
[Estimating diversity in networked ecological communities](https://academic.oup.com/biostatistics/article/23/1/207/5841114)

Eitherway, why is DivNet good? 
1) it addresses for compositionality
2) it uses covariate information
Why is DivNet Bad?
1) it poorly estimates diversity when datasets are based on [LV-models](https://en.wikipedia.org/wiki/Competitive_Lotka%E2%80%93Volterra_equations)
2) Has a higher standard error compared to other models (of significantly different design)

# Covariate information 






# Link
