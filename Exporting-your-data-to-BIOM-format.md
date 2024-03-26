By Angus Ball

# **This page is unfinished**












# **Below is when this tutorial was QIIME2 specific, maybe i'll have to make another page idk man**
# Introduction
Sometimes life suchs and this has been a multiday effort in sucking. I dont like qiime2's file structure and neither should you, eitherway lets get this over with, we need 3 seperate files to use in qiime, a metadata file, an otu table, and a taxonomy table. Lets start simple

# getting a metadata file
First you need [Keemei](https://keemei.qiime2.org/). download this package and follow the pictures and instructions to format your metadata file.

# Getting otu and taxonomy tables
then go to your linux box and download [biomformat](https://biom-format.org/index.html). PS. pip is a python command so you should have access but if you don't get rekt

Then in R 




then in the linux box
```
 biom convert -i ITS-dada2_nochim_tax.txt -o table.from_txt_json.biom --table-type="OTU table" --to-json
```

then in qiime2
```
qiime tools import --input-path table.from_txt_json.biom --type 'FeatureTable[Frequency]' --input-format BIOMV100Format --output-path table.qza
```

# Citations

The Biological Observation Matrix (BIOM) format or: how I learned to stop worrying and love the ome-ome.
Daniel McDonald, Jose C. Clemente, Justin Kuczynski, Jai Ram Rideout, Jesse Stombaugh, Doug Wendel, Andreas Wilke, Susan Huse, John Hufnagle, Folker Meyer, Rob Knight, and J. Gregory Caporaso.
GigaScience 2012, 1:7. doi:10.1186/2047-217X-1-7

Keemei: cloud-based validation of tabular bioinformatics file formats in Google Sheets. Rideout JR, Chase JH, Bolyen E, Ackermann G, González A, Knight R, Caporaso JG. GigaScience. 2016;5:27. http://dx.doi.org/10.1186/s13742-016-0133-6