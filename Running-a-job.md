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
