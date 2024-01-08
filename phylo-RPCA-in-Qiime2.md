By Angus Ball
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
```

- NOTE: Pip is a phython command, you should have pip access already but if not go download python
- Then lets load up our data

Go read my hamfisted attempt to make qiime2 compatible phyloseq objects and move this object into whatever linux box you're using:

Then activate Qiime2 and run this import command, it should generate a .qza file

```
qiime tools import --input-path ps.biom --type 'FeatureTable[Frequency]' --input-format BIOMV100Format --output-path ps.qza
```
```
qiime tools import --input-path asv_biom.biom --type 'FeatureTable[Frequency]' --input-format BIOMV100Format --output-path ts_feature-table.qza
Imported asv_biom.biom as BIOMV100Format to ts_feature-table.qza
(qiime2-amplicon-2023.9) aball@bang:~/phylo-RPCA/ULTRA$ qiime tools import --type 'FeatureData[Taxonomy]' --input-format HeaderlessTSVTaxonomyFormat --input-path tax.txt --output-path taxonomy.qza
Imported tax.txt as HeaderlessTSVTaxonomyFormat to taxonomy.qza
(qiime2-amplicon-2023.9) aball@bang:~/phylo-RPCA/ULTRA$ qiime tools import --input-path rep-seqs.fna --type 'FeatureData[Sequence]' --output-path rep-seqs.qza
Imported rep-seqs.fna as DNASequencesDirectoryFormat to rep-seqs.qza




qiime phylogeny align-to-tree-mafft-fasttree --i-sequences rep-seqs.qza --o-alignment aligned-rep-seqs.qza --o-masked-alignment masked-aligned-rep-seqs.qza --o-tree unrooted-tree.qza --o-rooted-tree rooted-tree.qza --p-n-threads 14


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

```
