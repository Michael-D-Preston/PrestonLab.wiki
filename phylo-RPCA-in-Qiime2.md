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
```
qiime tools import --input-path ps.biom --type 'FeatureTable[Frequency]' --input-format BIOMV100Format --output-path ps.qza
```


write.dataset.biom(ps = physeq_Key_WoutFUNG, filePATH = "C:\\Users\\angus\\OneDrive\\Documents\\Story\\Honours\\Rpackages\\", filePREFIX = "physeq_Key_WoutFUNG.txt", writeFASTA=TRUE, rename = TRUE)