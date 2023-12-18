# Introduction
By now you've gone through HPC how to guide, and the DADA2 pipeline on your home computer. This guide aims to be a complete walk through of the process in the HPC. There will be alot of overlap with the steps and explanations so I'll only be explaining the new HPC/full dataset code.

# The Protocol

1) Login to UNBC's VPN with [global protect portal](https://www2.unbc.ca/information-technology-services/vpn)
1) Move your data onto the HPC
	- On windows go to \"This PC\"
	- Click the three dots
	- Click map network drive
	- the folder is \\\\research-files.unbc.ca\researchHome\\\'username\'
	- Move your folder containing your demultiplexed sample data here
	- NO spaces or -dashes
1) login to PuTTY, username is \'username\'@klinaklini.unbc.ca
1) Run

'''
sinfo
'''
	- If some compute clusters are busy (and not \"idle\") Then move to that one
	- Compute cluster 1 is free for me so
1) Run >ssh computer1