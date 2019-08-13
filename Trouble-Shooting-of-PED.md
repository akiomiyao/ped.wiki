## PED stops at sort command
The sort command may almost all memory or may make too many temporary files.  
The sort option -S can limit the memory usage.  
Try to add ‘-S 100M’ for all sort command.

## PED doesn’t run on computer cluster
The script for launcher of qsub is for ‘Torque’ job scheduler.  
Path of working directory is stored in the environment variable ‘PBS_O_WORKDIR’ on Torque job scheduler.  
On Univa grid engine, path is stored in ‘SGE_O_WORKDIR’.

If your nodes of cluster can not find perl path, specify the perl path in qsub command.  
For example,  
qsub -S /usr/bin/perl -jc M.c8 -v target=target,ref=reference,margin=5 align.pl  

## Memory requirement
For analysis of human genome, 8 GB memory is enough.  
But for huge genome like as Wheat, at least 16GB memory is required. 32 GB is enough.
