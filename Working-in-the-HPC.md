# Introduction
Sweet you just got HPC access! We need this powerful computing power to run the DADA2 pipeline, after that you're on your own with your baby computer.

# Getting into the HPC

Download [PuTTY](https://www.putty.org/) on your computer. This is a program that allows us to talk into the HPC computer

How familiar are you with the nervous system of a cephalopod? Octopi have 9 brains, a central one and then one for each arm. You have just entered the central brain ['name'@klinaklini]$. It's bad form to run commands or download stuff in the main brain ***Dont import files or run commands in the central ssh***. So we want to go to one of the arm brains. Type in the command prompt:
> ssh compute1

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
You are on a linux cluster, its a different operating system like windows or mac, and you only get command line functionality. I'm gonna assume you know the common linux commands to move around and create files but if not [here you go](https://www.guru99.com/linux-commands-cheat-sheet.html?gpp&gpp_sid) 

So where are you?
> pwd

> /home/'name' 