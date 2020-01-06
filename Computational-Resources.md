We have a ton of computer power in the lab but sometimes it's a lot to keep track of.
The goal with this page is to make a guide to those resources, both to help newcomers to the group
and to help old folks remember what we have.

# Talapas

talapas is the HPC cluster here on campus. you can read about it [here](https://hpcf.uoregon.edu/)

We maintain a large partition of the cluster for ourselves. Currently we have 12 nodes that we have priority on that can be using the `kern` queue on the scheduler. We also have a large storage partition on the talapas system that is accessibled from `/projects/kernlab`. Make yourself a directory there to store your work. Also there is a bunch of shared data available in that volume-- please feel free to take a look around.

# sesame

sesame is the development server for the group. It's a monsterous machine, which is meant for you to write code on as well as do analysis on. It has 80 Intel Xeon Gold 6148 CPU cores running at 2.40GHz, ~400Gb of RAM, and 2 GeForce RTX 2070 GPUs with 8Gb of memory each.

You can log in to sesame at sesame.uoregon.edu


# deep
deep is a standalone GPU server. It has 40 CPU cores running Intel Xeon E5-2640 and 2.40Ghz, ~264Gb RAM, and 4 NVIDIA Titan Xp GPUs which each have 12Gb of memory. deep is meant for running deep learning stuff, thus the name, but you can run CPU jobs on it as well. deep has a volume for storage that you can access at `/data0`. Just make yourself a directory there.

You can log in to it at deep.uoregon.edu. 

## SSH Keys
Moving files between all these machines becomes a PITA if you have to constantly type your password. The solution-- set up your SSH keys! A simple walk through of that can be found [here](https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys--2)