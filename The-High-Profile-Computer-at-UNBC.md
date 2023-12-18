# Introduction
Hi! Genome Quebec gave us a bunch of data and my baby little computer isnt cool enough to process it all in a meaningful amount of time so I (we) need something a bit bigger...

# Getting HPC access 
You'll need UNBC high profile computer (HPC) access, go [here](https://web.unbc.ca/~hpcweb/) and request access 

# Getting into the HPC
First and foremost, be in the UNBC wifi - I know it sucks but all this won't work unless you are. What if you're not at the university you say!? well [load up a unbc desktop on a VPN](https://www2.unbc.ca/information-technology-services/vpn) and then follow along. 

Download [PuTTY](https://www.putty.org/) on your computer. This is a program that allows us to talk into the HPC computer
In PuTTY under host name enter \'username\'@klinaklini.unbc.ca and click open


How familiar are you with the nervous system of a cephalopod? Octopi have 9 brains, a central one and then one for each arm. You have just entered the central brain ['name'@klinaklini]$. It's bad form to run commands or download stuff in the main brain ***Dont import files or run commands in the central ssh***. So we want to go to one of the arm brains. Type in the command prompt:
> ssh compute1

>['name'@compute1]$

to go to arm brain 1 (There are 16 compute clusters total. 
Sweet! What if you don't want to be in compute1?
> exit

And if you want to leave the HPC, again just type
> exit

Depending on whos online with you, different compute's will be busy
type
> sinfo

to see if any of the compute clusters are active (and then don't choose to go to that one)
All of the clusters are idle rn for me

So I will go to compute1 for the next couple things.

# Penguins and moving around 
You are on a linux cluster, its a different operating system like windows or mac, and you only get command line functionality. I'm gonna assume you know the common linux commands to move around and create files but if not [here you go](https://www.guru99.com/linux-commands-cheat-sheet.html?gpp&gpp_sid), and yknow what just do this [tutorial](http://korflab.ucdavis.edu/bootcamp.html) but honestly this [tutorial](https://wgpages.netlify.app/bash/) is really good too and has alot of indepth commands  

So where are you?
> pwd

> /home/'name' 

You are in the home directory, and just like being in the central brain, you don't want to store or do stuff here.
Go to your research folder!
> cd /data/researchHome/'name'/

any cool files in here?
> ls

> :(

Nothing! ugh 

Side point. Copy and paste wont work in the command line prompt, you instead copy normally, but right click to paste

# how to import files into your HPC folder so you can do cool stuff
You can download WinSCP to move files into the HPC. I haven't done this so idk how it works, or you can use in windows built in functionalities.
Open windows folders, go to "this PC", there are three dots click em, and then click "map network drive", in folder write
> \\\\research-files.unbc.ca\researchHome\\\'username'

Finish
Now you should be able to put files here and then see them in your research space!

On a mac? (boo) Follow the directions under mount 'researchHome' locally [Here](https://web.unbc.ca/~hpcweb/)

# Running R

Finally time to run R, and know we are getting old school command line R, not any cringe R studio kinda stuff. 
First load gnu8
> module load gnu8

Then load R
> module load R

Then run R
> R

And you're in! you can now act like this is R (because it is!)
I'll see you next episode when I figure out how to run R and the data2 pipeline!



