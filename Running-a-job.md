### ``slurm`` and ``sbatch``

``sbatch`` is the main execution command for the job scheduler (``slurm``). It spools up an execute node for long-term or compute intensive tasks such as assemblies, blasts, or other things of that nature.

``sbatch`` can be run from a login node with the command

```
sbatch shell.script
```

#### The Header

```
#!/bin/bash
## Job Name
#SBATCH --job-name=myjob
## Allocation Definition
#SBATCH --account=merlab
#SBATCH --partition=merlab
## Nodes
#SBATCH --nodes=n   
## Walltime (days-hours:minutes:seconds format)
#SBATCH --time=dd-hh:mm:ss
## Memory per node
#SBATCH --mem=500G
##turn on e-mail notification
#SBATCH --mail-type=ALL
#SBATCH --mail-user=$USER
## Specify the working directory for this job
#SBATCH --chdir=/gscratch/merlab/path/to/your/desired/directory
```
#### Bolded sections must be changed prior to execution.

- ``--job-name=myjob`` is just an identifier for the system. It's what shows up in scontrol and squeue calls.

- ``--nodes=n`` Replace n with the number of nodes (maximum 1 for MERLab).

- ``--time=dd-hh:mm:ss`` is the "wall" time, or how long we are reserving the node for our use. This argument requires some consideration and knowledge about the program you're running prior to execution. Selecting too little wall time will cause the scheduler to kill your process mid-run when time runs out. Selecting too much time limits other's ability to use Klone functions, but the scheduler releases a node upon program completion usually, so this is a secondary consideration.

- ``--mem=500G`` specifies how much memory (RAM) to allocate to the process.

- ``--chdir=/gscratch/merlab/path/to/your/desired/directory`` indicates the working directory where output will be written, and how things will be referenced inside of the home node. Ideally this will be on the /gscratch/merlab/ drive, but there's no requirement for this. See the Data storage & system organization section of the wiki for more info.


#### The execute portion

This section contains the commands you want executed. You can treat it like the command line in that it executes commands sequentially as input. These can include program calls, module loading, making directories, etc. See the Full Example script below.

#### Full example script from Steven Roberts Lab
The script below (named Plat_Illu_Run2.sh) specifies a job called "Oly_Platanus_Illu" and requests a single node, 720hrs of computing time, using 500G of RAM.

NOTE: Since only a single node is requested, another job could be submitted and run simultaneously on our other node, but the job would have to request <=128GB of RAM (the max on the available node).

The actual jobs that follow the sbatch header loads the Anaconda module (which is used to load a Python environment), makes a new directory in /scr/srlab/seanb80/plat_illu_tmp, runs the platanus program on a set of files, and then runs the redundans programm on a set of files.

To run the script below, one would enter the following in a login node: sbatch -p srlab -A srlab Plat_Illu_Run2.sh

```
#!/bin/bash
## Job Name
#SBATCH --job-name=Oly_Platanus_Illu
## Resources
## Nodes
#SBATCH --nodes=1
## Walltime (720 hours)
#SBATCH --time=720:00:00
## Memory per node
#SBATCH --mem=500G
## Specify the working directory for this job
#SBATCH --chdir=/gscratch/srlab/data/Oly_Plat_Illu2/

module load anaconda2_4.3.1

mkdir -p /scr/srlab/seanb80/plat_illu_tmp

/gscratch/srlab/programs/platanus_1.2.4/platanus assemble -f /gscratch/srlab/data/OlyData/Illumina/trimmed/*.fq.fq -t 28 -k 20 -u 0.2 -o Oly_Out_ -m 500

/gscratch/srlab/programs/redundans/redundans.py -t 28 -v -l /gscratch/srlab/data/OlyData/PacBio/170210_PCB-CC_MS_EEE_20kb_P6v2_D01_1_filtered_subreads.fastq /gscratch/srlab/data/OlyData/PacBio/170228_PCB-CC_AL_20kb_P6v2_C01_1_filtered_subreads.fastq /gscratch/srlab/data/OlyData/PacBio/170228_PCB-CC_AL_20kb_P6v2_D01_1_filtered_subreads.fastq /gscratch/srlab/data/OlyData/PacBio/170228_PCB-CC_AL_20kb_P6v2_E01_1_filtered_subreads.fastq /gscratch/srlab/data/OlyData/PacBio/170307_PCB-CC_AL_20kb_P6v2_C01_1_filtered_subreads.fastq /gscratch/srlab/data/OlyData/PacBio/170307_PCB-CC_AL_20kb_P6v2_C02_1_filtered_subreads.fastq /gscratch/srlab/data/OlyData/PacBio/170314_PCB-CC_20kb_P6v2_A01_1_filtered_subreads.fastq /gscratch/srlab/data/OlyData/PacBio/170314_PCB-CC_20kb_P6v2_A02_1_filtered_subreads.fastq  /gscratch/srlab/data/OlyData/PacBio/170314_PCB-CC_20kb_P6v2_A03_1_filtered_subreads.fastq /gscratch/srlab/data/OlyData/PacBio/170314_PCB-CC_20kb_P6v2_A04_1_filtered_subreads.fastq -f /gscratch/srlab/data/Oly_Plat_Illu/Oly_Out__contig.fa -o /gscratch/srlab/data/Oly_Redundans_Run2

```