<h1>CAIR User Guide</h1>

This user guide is created to navigate through CAIR's system. 

<h2>Make an Account<h2>

Request an account here: [[https://www.mun.ca/research/cair/request-an-account/]]

You will receive two pdf files from CAIR. One contains your credentials.

<h2>Log in to CAIR</h2>

CAIR is accessed using ssh (command line). CAIR is not accessible from the general internet. There are special designated access points for CAIR. One option is `garfield.cs.mun.ca`.

First, connect to garfield using your MUN credentials: \
`ssh username@garfield.cs.mun.ca`

From garfield, connect to CAIR using your CAIR credentials: \
`ssh username@login1.cair.mun.ca`

<h2>Running your First Job</h2>

Do not run code on the login node directly.

All work should be run using CAIR's job scheduling system. This takes your work and runs it on CAIR compute nodes when the resources are available, making sure that everyone has fair access to the system.

You need to write a job script. Here is a basic job script:

```
#!/bin/bash
#BSUB -J jobname
#BSUB -o output.log
#BSUB -e error.log
#BSUB -n num_cores
#BSUB -W 00:15

# Load required modules
module load modulename

# Example command to execute in this job
# (Replace next line with your actual command)
python my-python-script.py
```

Replace the command at the bottom of the script with your actual command.

Replace the `-n num_cores` with the number of CPU cores that you want to use. For example, `-n 8` will ask the job scheduling system for 8 cores.

Replace the `-W walltime` with the maximum time to allocate to the execution of your job. It is in the format of `hh:mm`, which is number of hours and minutes. For example, `-W 02:00` will request 2 hours. It  If your job has not finished running in 2 hours, then the scheduler will stop your job anyway.

Save your job submission script to file, for example, `job.sh`.

Submit your job to the job scheduler using \
`bsub < job.sh`.

You can view the status of your running job using `bjobs`.

For more details on job submission, see [Job Submission](Job-Submission).

<h2>Modules</h2>

CAIR uses modules to handle different versions of multiple packages. Loading a new package or changing its version is simple.

`module avail` will list currently available packages. For example, there are multiple available versions of Python:
```
python/3.8.18
python/3.8.18-2
python/3.11.9
python/3.12.3
```

To load version 3.12.3, use `module load python/3.12.3`. Your Python version is now 3.12.3.

More detailed guides:
- [Jupyter Notebooks](Jupyter-Notebook)
- [Submitting Jobs]

