# GMU ARGO
The Argo cluster consists of 84 nodes with over 1600 CPU cores and 44 GPUs. Preinstalled software is managed by a system called environment modules. 

## Slurm
Slurm is Argo's resource manager/job scheduler. Programs that users want to run are submitted to slurm as jobs on the head node. Slurm is able to schedule the jobs to run on the nodes using a shell script.

### Parameters 
Partition: Specify priority level by length of time to run, type of node (normal or big mem (>=40GB)), and gpu.
Priority level : LoPri = up to 5 days, HiPri = up to 12 hours

## Parallelism: 
Array Job: A program is ran independently many times. Example that was given was 30000%50 = 50 jobs at a time and up to 30000 times (not a limit).
Parallel processes: Allows multiple programs to communicate with each other through sockets. Multiple MPI libraries available.

## Storage
Two options here: Home directory(on the head node) can store up to 50GB with no time limit. %SCRATCH directory available with unlimited storage however a 120 day time limit is imposed. Jobs can not write to home and home is read only from the compute nodes.

## Containers and Orchestrators
Singularity container system installed on Argo. Singularity is able to run and pull images from docker hub. A simple docker image was created, pushed to docker hub, and imported into GMU Argo successfully. 
There isn't any container orchestrator available on Argo. Attempts were made to install kubernetes/docker on Argo but requires root privileges. 



