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
- The file path for cutadapt is then /home/aball/.local/lib/python3.9/site-packages
- you can check by running
```
python3 -m pip list -v
```

- Lets load up R
```
module load gnu8
module load R
R
```
-Then we need to download our packages!
```
install.packages("BiocManager")
```
>would you like to use a personal library
```
yes
```
> Can we install packages into this file?
```
yes
```
> Please select CRAN mirror
```
13
```
- Then it installs Bioconductor
- Then we install devtools
```
install.pac
```




