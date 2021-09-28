We have a ton of computer power in the lab but sometimes it's a lot to keep track of.
The goal with this page is to make a guide to those resources, both to help newcomers to the group
and to help old folks remember what we have.

# Talapas

talapas is the HPC cluster here on campus. you can read about it [here](https://hpcf.uoregon.edu/)

We maintain a large partition of the cluster for ourselves. Currently we have 12 nodes that we have priority on that can be using the `kern` queue on the scheduler. We also have a large storage partition on the talapas system that is accessibled from `/projects/kernlab`. Make yourself a directory there to store your work. Also there is a bunch of shared data available in that volume-- please feel free to take a look around.

To run a job, you'll need to specify the account and the partition, for instance by setting these
at the top of your sbatch script to
```
#SBATCH --account=kernlab
#SBATCH --partition=kern
```

## Resource allocation

talapas uses [SLURM](https://slurm.schedmd.com/overview.html) to manage job scheduling and resources allocation.
SLURM decides which jobs to run and in which order to run them.
As a user, you have to specify how much resources (e.g., number of cpus, ram memory) your jobs will need.
It is important that you allocate the right amount of resources to your jobs, otherwise those resources will be wasted (i.e., they will be allocated in vain to your job and prevent other jobs from using it).
It can be tricky to figure out exactly how much ram (in particular) your job will need.
To avoid waste, you can always start supplying a conservative amount of resources to your jobs and increase if they fail.
A good starting point could be to allocate 4Gb of RAM for every 1 CPU.

Once your job is finalized, you can check how much resources exactly it used by running `seff <job-id>`.
If you notice your jobs are using way less resources than what you allocated, revise accordingly.
For repetitive jobs such as replicates of a simulation or processing of multiple, similar sized genomic data, you could:

- run your simulation/pipeline two or three times with a bit more resources than you think it will need
- upon finalization, check how much ram and cpus your jobs used with `seff`
- adjust the resources allocated with some excess margin (e.g., by allocating 20% more RAM than the mean amount of ram your test jobs used).

If you are using `snakemake` to manage your analyses, then you could allow `snakemake` to adapt the amount of resources it uses by using the parameter `attempt` (see [here](https://snakemake.readthedocs.io/en/stable/snakefiles/rules.html?highlight=attempt#resources)).

# sesame

sesame is the development server for the group. It's a monsterous machine, which is meant for you to write code on as well as do analysis on. It has 80 Intel Xeon Gold 6148 CPU cores running at 2.40GHz, ~400Gb of RAM, and 2 GeForce RTX 2070 GPUs with 8Gb of memory each.

You can log in to sesame at sesame.uoregon.edu


# deep
deep is a standalone GPU server. It has 40 CPU cores running Intel Xeon E5-2640 and 2.40Ghz, ~264Gb RAM, and 4 NVIDIA Titan Xp GPUs which each have 12Gb of memory. deep is meant for running deep learning stuff, thus the name, but you can run CPU jobs on it as well. deep has a volume for storage that you can access at `/data0`. Just make yourself a directory there.

You can log in to it at deep.uoregon.edu. 

## SSH Keys
Moving files between all these machines becomes a PITA if you have to constantly type your password. The solution-- set up your SSH keys! A simple walk through of that can be found [here](https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys--2)

# Setting up your python environment on Talapas

One way to make sure you've got the python libraries you need,
especially if you need up-to-date tskit, for instance, is to use conda.
First, you need to install your own conda. You can get the link to a different installer script
from [this page](https://docs.conda.io/en/latest/miniconda.html#linux-installers).
You also need to decide where to install it to - I'm installing it under `/projects/haldane/plr/miniconda3`:
```
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh -p /projects/haldane/plr/miniconda3
```
You'll have to say `yes` to the license, as well as saying `yes` to
```
Do you wish the installer to initialize Miniconda3 by running conda init? [yes|no]
```
Why should you install your *own* conda? Isn't this the point of having shared computing infrastructure?
Well, it turns out that all this stuff is so fragile that you'll have to "turn it all off and turn it back on again"
before too long, meaning to `rm -rf /projects/haldane/plr/miniconda3` and re-install it from scratch.

Then, navigate to the folder your project is in,
and set up an environment:
this will be a python3.8 environment called `treestuff`:
```
conda create -n treestuff python=3.8
```
I'm saying python 3.8 because we need at least 3.7 and I don't know what the default would be.

Ok, now you can "activate" your virtual environment, meaning tell the computer to start using
the `python` associated which this new environment (and it's packages) you've made!
And, you should *verify* that you're *actually using the `python3` from the environment that you just installed
by checking the location of the program that is called when you run `python3`:
```
conda activate treestuff
which python3
# should say /projects/haldane/plr/miniconda3/envs/treestuff/bin/python3
```
You'll know you're in your new environment because the prompt will say `(treestuff)` at the start.
You can run `conda deactivate` *twice* to turn it off.
*Note:* `which python` will give you the same thing, but typing `python3` instead of `python` is a good habit,
since in some systems, `python` defaults to `python2`.

Now, install packages that you need. You *could* install these via conda,
but it sometimes works better to just install them with pip, like for instance:
```
python3 -m pip install tskit msprime pyslim
```

To run slurm jobs using your new conda environment, you need to activate it *before* running `sbatch`;
then your slurm jobs will inherit the environment.

## SLiM on talapas

Great! What about SLiM? That's available through the modules on talapas:
```
module use /projects/apps/shared/modulefiles/
module load gcc SLiM
```
Then, you should check the version of SLiM:
```
slim -v
```
and if it's out of date, let Peter know to update it.


# Lab Printer

The IP is: `10.128.42.12`.