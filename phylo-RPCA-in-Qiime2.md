By Angus Ball

# **This page is unfinished**

# Introduction
Welcome to the phylo-rpca tutorial, I've already explained the theory of this in the [[Beta Diversity]] page so go there for a refresher. This tutorial also assumes you have [[Qiime2]] set up. Anyways without further ado...


# quick reference to how I'll format this document
- This is the step

```
This is the code you'll run, note the copy button --->
```

> This is the output

- Step 2
	- These are bonus facts that I want to say, 
	- or sub steps

# installation

- start in Qiime2 and run

```
pip install gemelli

pip install empress
```

- NOTE: Pip is a phython command, you should have pip access already but if not go download python
- Then lets load up our data


pip install git+https://github.com/biocore/gemelli.git@jointrpca

/home/aball/anaconda/envs/qiime2-amplicon-2023.9/lib/python3.8/site-packages


Go read my hamfisted attempt to make qiime2 compatible phyloseq objects and move this object into whatever linux box you're using:

Then activate Qiime2 and run this import command, it should generate a .qza file

```
qiime tools import --input-path ULTRA_biom_bracketsandtaxfixed.biom --type 'FeatureTable[Frequency]' --input-format BIOMV100Format --output-path ps.qza
```
```
qiime tools import --input-path asv_biom.biom --type 'FeatureTable[Frequency]' --input-format BIOMV100Format --output-path ts_feature-table.qza

Imported asv_biom.biom as BIOMV100Format to ts_feature-table.qza

(qiime2-amplicon-2023.9) aball@bang:~/phylo-RPCA/ULTRA$ qiime tools import --type 'FeatureData[Taxonomy]' --input-format HeaderlessTSVTaxonomyFormat --
input-path tax.txt --output-path taxonomy.qza

Imported tax.txt as HeaderlessTSVTaxonomyFormat to taxonomy.qza

(qiime2-amplicon-2023.9) aball@bang:~/phylo-RPCA/ULTRA$ qiime tools import --input-path rep-seqs.fna --type 'FeatureData[Sequence]' --output-path rep-
seqs.qza

Imported rep-seqs.fna as DNASequencesDirectoryFormat to rep-seqs.qza

qiime metadata tabulate \
    --m-input-file sample-metadata.tsv \
    --o-visualization sample-metadata.qzv


qiime phylogeny align-to-tree-mafft-fasttree \
 --i-sequences rep-seqs.qza \
 --o-alignment aligned-rep-seqs.qza \
 --o-masked-alignment masked-aligned-rep-seqs.qza \
 --o-tree unrooted-tree.qza \
 --o-rooted-tree rooted-tree.qza \
 --p-n-threads 10


qiime gemelli phylogenetic-rpca-with-taxonomy \
    --i-table ts_feature-table.qza \
    --i-phylogeny rooted-tree.qza \
    --m-taxonomy-file taxonomy.qza \
    --p-min-feature-count 10 \
    --p-min-sample-count 500 \
    --o-biplot phylo-ordination.qza \
    --o-distance-matrix phylo-distance.qza \
    --o-counts-by-node-tree phylo-tree.qza \
    --o-counts-by-node phylo-table.qza \
    --o-t2t-taxonomy phylo-taxonomy.qza


qiime empress community-plot\
    --i-tree phylo-tree.qza\
    --i-feature-table ts_feature-table.qza\
    --i-pcoa phylo-ordination.qza\
    --m-sample-metadata-file sample-metadata.tsv\
    --m-feature-metadata-file phylo-taxonomy.qza\
    --p-filter-missing-features\
    --p-number-of-features 50\
    --o-visualization phylo-rpca-empress.qzv

qiime diversity beta-group-significance \
    --i-distance-matrix phylo-distance.qza \
    --m-metadata-file sample-metadata.tsv \
    --m-metadata-column Amd \
    --p-method permanova \
    --o-visualization phylo-BodySite_significance.qzv

qiime qurro loading-plot \
    --i-ranks phylo-ordination.qza \
    --i-table phylo-table.qza \
    --m-sample-metadata-file sample-metadata.tsv \
    --m-feature-metadata-file phylo-taxonomy.qza \
    --o-visualization qiime2-moving-pictures-tutorial/phylo-qurro_plot.qzv
```
