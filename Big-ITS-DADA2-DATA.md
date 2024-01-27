By Angus Ball

# Introduction
By now you've gone through HPC how to guide, and the DADA2 pipeline on your home computer. This guide aims to be a complete walk through of the process in the HPC. There will be alot of overlap with the steps and explanations so I'll only be explaining the new HPC/full dataset code.

# quick reference to how I'll format this document
- This is the step

```
This is the code you'll run, note the copy button --->
```

> This is the output

- Step 2
	- These are bonus facts that I want to say, 
	- or sub steps


# The Protocol

- Login to UNBC's VPN with [global protect portal](https://www2.unbc.ca/information-technology-services/vpn)
- Move your data onto the HPC
	- On windows go to \"This PC\"
	- Click the three dots
	- Click map network drive
	- the folder is \\\\research-files.unbc.ca\researchHome\\\'username\'
	- Move your folder containing your demultiplexed sample data here
	- NO spaces or -dashes
- login to PuTTY, username is \'username\'@klinaklini.unbc.ca
- Lets check if your data was transported correctly
```
 cd /data/researchHome/\'Username\'
 ls
```
> LisaProject
- Reminder, copy/paste doesn't work in command line, copy like normal, but paste is right click!
- Therefore our data is in /data/researchHome/aball/LisaProject
- With our samples in the computer lets get into a compute cluster and start running code!
- Find which compute clusters are available
```
sinfo
```
> PARTITION AVAIL  TIMELIMIT  NODES  STATE NODELIST

> defq*        up   infinite     16   idle compute[1-16]

- If some compute clusters are busy (and not \"idle\") Then move to that one
- Compute cluster 1 is free for me so
- To move to the compute cluster 
```
ssh computer1
```
- Before starting in R we need to download cutadapt
```
 cd /data/researchHome/\'Username\'
wget https://bootstrap.pypa.io/get-pip.py
python3 get-pip.py --user
cd .local/bin
pip install cutadapt
```
- This in theory downloads cutadapt but always check
```
python3 -m cutadapt --version
```
> 3.7
- The file path for cutadapt is then /home/aball/.local/bin/cutadapt

The following information is incorrect. But I've left it bc its a good command to know
- you can check by running
```
python3 -m pip list -v
```

Make sure you bring in all your data and know where its stored.
Mine is in /home/aball/lisadata/lisafastq

- Lets load up R
```
module load gnu8
module load R
R
```


What happens next depends on how the HPC works, so we'll assume you have all the packages you need ect.

in R....
This is pretty much the same as in the other R notebook [DADA2 ITS test run](https://angusball.github.io/PrestonLab/DADA2%20script%20notebook.nb.html) so I'll only explain the new weird stuff needed to work within the HPC

```
library(dada2)
library(ShortRead)
library(Biostrings)

path <- "/home/aball/lisadata/lisafastq" #location of data
list.files(path) #Double check all your files are here

#organize files
fnFs <- sort(list.files(path, pattern = "R1.fastq.gz", full.names = TRUE)) #F orward
fnRs <- sort(list.files(path, pattern = "R2.fastq.gz", full.names = TRUE)) #R everse

allOrients <- function(primer) {
    # Create all orientations of the input sequence
    require(Biostrings)
    dna <- DNAString(primer)  # The Biostrings works w/ DNAString objects rather than character vectors
    orients <- c(Forward = dna, Complement = Biostrings::complement(dna), Reverse = Biostrings::reverse(dna),
        RevComp = Biostrings::reverseComplement(dna))
    return(sapply(orients, toString))  # Convert back to character vector
}
FWD.orients <- allOrients(FWD)
REV.orients <- allOrients(REV)
FWD.orients

fnFs.filtN <- file.path(path, "filtN", basename(fnFs)) # Put N-filtered files in filtN/ subdirectory
fnRs.filtN <- file.path(path, "filtN", basename(fnRs))
filterAndTrim(fnFs, fnFs.filtN, fnRs, fnRs.filtN, maxN = 0, multithread = TRUE)
```
Hey! did you get a scary error message saying some whole samples didn't pass the filter? Don't immediately panic! For me these were just the blank PCR samples 

```
primerHits <- function(primer, fn) {
    # Counts number of reads in which the primer is found
    nhits <- vcountPattern(primer, sread(readFastq(fn)), fixed = FALSE)
    return(sum(nhits > 0))
}
rbind(FWD.ForwardReads = sapply(FWD.orients, primerHits, fn = fnFs.filtN[[1]]), FWD.ReverseReads = sapply(FWD.orients,
    primerHits, fn = fnRs.filtN[[1]]), REV.ForwardReads = sapply(REV.orients, primerHits,
    fn = fnFs.filtN[[1]]), REV.ReverseReads = sapply(REV.orients, primerHits, fn = fnRs.filtN[[1]]))
```
This still only prints out the reads for the first sample, but since all the samples came from the same sequencing run, they will theoretically operate the same and we only need to spot check one or two samples.
```
cutadapt <- "/home/aball/.local/bin/cutadapt"
path.cut <- file.path(path, "cutadapt")
if(!dir.exists(path.cut)) dir.create(path.cut) #this creates a cutadapt file
fnFs.cut <- file.path(path.cut, basename(fnFs))
fnRs.cut <- file.path(path.cut, basename(fnRs))

#Hey this whole thing breaks if you have alot of spaces in your path names so uhhh don't do that

FWD.RC <- dada2:::rc(FWD)
REV.RC <- dada2:::rc(REV)
# Trim FWD and the reverse-complement of REV off of R1 (forward reads)
R1.flags <- paste("-g", FWD, "-a", REV.RC) 
# Trim REV and the reverse-complement of FWD off of R2 (reverse reads)
R2.flags <- paste("-G", REV, "-A", FWD.RC) 
# Run Cutadapt
for(i in seq_along(fnFs)) {
  system2(cutadapt, args = c(R1.flags, R2.flags, "-n", 2, # -n 2 required to remove FWD and REV from reads
                             "-o", fnFs.cut[i], "-p", fnRs.cut[i], # output files
                             fnFs.filtN[i], fnRs.filtN[i])) # input files
}

#Checking if it worked
rbind(FWD.ForwardReads = sapply(FWD.orients, primerHits, fn = fnFs.cut[[1]]), FWD.ReverseReads = sapply(FWD.orients,
    primerHits, fn = fnRs.cut[[1]]), REV.ForwardReads = sapply(REV.orients, primerHits,
    fn = fnFs.cut[[1]]), REV.ReverseReads = sapply(REV.orients, primerHits, fn = fnRs.cut[[1]]))

cutFs <- sort(list.files(path.cut, pattern = "R1.fastq.gz", full.names = TRUE))
cutRs <- sort(list.files(path.cut, pattern = "R2.fastq.gz", full.names = TRUE))
```


**This is different than the test data!**
You're samples will have different naming schemes, therefore you'll have to change this code to fit your data. Now this uses regex expressions which are hard and complicated :(. 

here is an unadultered sample name: 
MI.M03992_0831.001.FLD_ill_028_i7---IDT_i5_8.LW43_R1.fastq.gz

the first function...

```
get.sample.name <- function(fname) strsplit(basename(fname), "_")[[1]][7]
```
can be read as create an object with the function split the string (the name) at every _ and keep the 7th one
i.e. you run the command and 

>MI.M03992_0831.001.FLD_ill_028_i7---IDT_i5_8.LW43_R1.fastq.gz

becomes

>"MI.M03992" "0831.001.FLD" "ill" "028" "i7---IDT" "i5" "8.LW43" "R1.fastq.gz"

```
sample.names <- unname(sapply(cutFs, get.sample.name))
get.sample.name.2 <- function(fname) strsplit(basename(fname), "[.]")[[1]][2]
sample.names <- unname(sapply(sample.names, get.sample.name.2))
head(sample.names)
```
>