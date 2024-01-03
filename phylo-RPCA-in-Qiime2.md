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




