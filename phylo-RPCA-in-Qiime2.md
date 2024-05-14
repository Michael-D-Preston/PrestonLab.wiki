By Angus Ball

# **This page is unfinished**


/home/aball/anaconda/envs/qiime2-amplicon-2023.9/lib/python3.8/site-packages/gemelli

preprocessing.py
```
np.seterr(divide = 'ignore', invalid='ignore')
```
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
qiime phylogeny align-to-tree-mafft-fasttree \
 --i-sequences rep-seqs.qza \
 --o-alignment aligned-rep-seqs.qza \
 --o-masked-alignment masked-aligned-rep-seqs.qza \
 --o-tree unrooted-tree.qza \
 --o-rooted-tree rooted-tree.qza \
 --p-n-threads 10
```
> Saved FeatureData[AlignedSequence] to: aligned-rep-seqs.qza

> Saved FeatureData[AlignedSequence] to: masked-aligned-rep-seqs.qza

> Saved Phylogeny[Unrooted] to: unrooted-tree.qza

> Saved Phylogeny[Rooted] to: rooted-tree.qza


```
qiime gemelli phylogenetic-rpca-with-taxonomy \
    --i-table table.qza \
    --i-phylogeny rooted-tree.qza \
    --m-taxonomy-file taxonomy.qza \
    --p-min-feature-count 10 \
    --p-min-sample-count 500 \
    --o-biplot phylo-ordination.qza \
    --o-distance-matrix phylo-distance.qza \
    --o-counts-by-node-tree phylo-tree.qza \
    --o-counts-by-node phylo-table.qza \
    --o-t2t-taxonomy phylo-taxonomy.qza
```


```
qiime empress community-plot\
    --i-tree phylo-tree.qza\
    --i-feature-table table.qza\
    --i-pcoa phylo-ordination.qza\
    --m-sample-metadata-file sample-metadata.txt\
    --m-feature-metadata-file taxonomy.qza\
    --p-filter-missing-features\
    --p-number-of-features 50\
    --o-visualization phylo-rpca-empress.qzv
```

```
qiime diversity beta-group-significance \
    --i-distance-matrix phylo-distance.qza \
    --m-metadata-file sample-metadata.txt \
    --m-metadata-column Amd \
    --p-method permanova \
    --o-visualization phyloRPCA_Amd_significance.qzv
```

```
qiime diversity beta-group-significance \
    --i-distance-matrix phylo-distance.qza \
    --m-metadata-file sample-metadata.txt \
    --m-metadata-column Inoculum\
    --p-method permanova \
    --o-visualization phyloRPCA_Inoculum_significance.qzv
```
```
qiime qurro loading-plot \
    --i-ranks phylo-ordination.qza \
    --i-table phylo-table.qza \
    --m-sample-metadata-file sample-metadata.txt \
    --m-feature-metadata-file taxonomy.qza \
    --o-visualization phyloRPCA_qurro_plot.qzv
```
