By Angus Ball

# Introduction
Welcome to the reading list! these papers are gonna be very dense and wide ranging. I'm not anticipating you'll want to read cover to cover so some tips. With the more review papers just read the sections of metabarcoding or amplicon sequencing. Metagenomics is not something you should be worrying within this analysis. Second with some of the heavier stat packages papers I'll be real, I didn't read exactly the code of how these programs work. I'd pay attention to the general statistical techniques used (i.e. matrix completion, linear models ect). BUT you should definitely understand how these different packages are judged (e.g. sensitivity versus specificity, or type 1/2 errors ect). As long as you feel comfortable with your understanding of what you're using :-). 

PS. I'll be citing these papers through the specific analysis sections so don't feel like you need to read everything here before you start. You can do it piecemeal.

Eitherway...

# Some introductory review papers

[A primer and discussion on DNA-based microbiome data and related bioinformatics analyses](https://osf.io/preprints/osf/3dybg)

[Identifying biases and their potential solutions in human microbiome studies](https://microbiomejournal.biomedcentral.com/articles/10.1186/s40168-021-01059-0)

[DNA Metabarcoding for the Characterization of Terrestrial Microbiota—Pitfalls and Solutions](https://www.mdpi.com/2076-2607/9/2/361)

# Transformations and data structure

[Microbiome Datasets Are Compositional: And This Is Not Optional](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5695134/pdf/fmicb-08-02224.pdf)

[Compositional analysis: a valid approach to analyze microbiome high-throughput sequencing data](https://cdnsciencepub.com/doi/10.1139/cjm-2015-0821)

[A review of normalization and differential abundance methods for microbiome counts data](https://wires.onlinelibrary.wiley.com/doi/10.1002/wics.1586)

[Naught all zeros in sequence count data are the same](https://www.biorxiv.org/content/10.1101/477794v2)

# Differential abundance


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

# Beta diversity

[Compositionally Aware Phylogenetic Beta-Diversity Measures Better Resolve Microbiomes Associated with Phenotype](https://journals.asm.org/doi/10.1128/msystems.00050-22)

[A Novel Sparse Compositional Technique Reveals Microbial Perturbations](https://journals.asm.org/doi/10.1128/msystems.00016-19)

# Alpha diversity

[Rarefaction, Alpha Diversity, and Statistics](https://www.frontiersin.org/articles/10.3389/fmicb.2019.02407/full)

[Estimating diversity in networked ecological communities](https://academic.oup.com/biostatistics/article/23/1/207/5841114)

[Improved detection of changes in species richness in high diversity microbial communities](https://academic.oup.com/jrsssc/article/66/5/963/7058270)

# Functional annotation

[Inferring microbiota functions from taxonomic genes: a review](https://academic.oup.com/gigascience/article/doi/10.1093/gigascience/giab090/6505123)


# Network analysis

## Barest of minimum:

Also give this bad boy a proper read for a comparison of network analysis methods: [Network analysis methods for studying microbial communities: A mini review](https://www.csbj.org/article/S2001-0370(21)00182-3/fulltext)

I've decided the package to use is NetCoMi, mostly for it's ability for comparative network analysis. If you plan on using this program go read the paper: [NetCoMi: network construction and comparison for microbiome data in R](https://academic.oup.com/bib/article/22/4/bbaa290/6017455)

And as much as you emotionally can of the [supplementary data](https://academic.oup.com/bib/article/22/4/bbaa290/6017455#supplementary-data)
 
## Shocker network analysis is hard, here are some other resources

This is a good paper for an oversight of what network analysis actually is (Read this paper first): [Connect the dots: sketching out microbiome interactions through networking approaches](https://www.oaepublish.com/articles/mrr.2023.25)

Go watch this youtube video for a verbal explanation of network analysis: [From hairballs to hypotheses: network analysis... - Karoline Faust - MICROBIOME - ISMB/ECCB 2023](https://www.youtube.com/watch?v=LuhrWf9t_oM)

[Open challenges for microbial network construction and analysis](https://academic.oup.com/ismej/article/15/11/3111/7474352)

I'm so sorry... This is 19 pages of heavy hard text. I take no joy in making it a required reading and yet it is. Mercy: [From diversity to complexity: Microbial networks in soils](https://www.sciencedirect.com/science/article/pii/S003807172200061X?via%3Dihub)


