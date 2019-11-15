## PED stops at sort command
The sort command with default setting may use almost all memory.  
During the sorting, execution of other process which require large memory causes the freeze of sort.   
The sort option -S can limit the memory usage.  
Try to specify ‘-S 1M’ for sort command in 'common.pl'.  
Sometimes, Gnu sort freezes in the case of 100M or more buffer size.  
FreeBSD sort is no problem for specify '-S 100M'.  
Comparison of 1M and 10M options, '-S 1M' is faster than '-S 10M', but makes a lot of temporally files.    

## PED doesn’t run on computer cluster
The script for launcher of qsub is for ‘Torque’ job scheduler.  

If your nodes of cluster can not find perl path, specify the perl path in qsub command.  
For example,  
qsub -S /usr/bin/perl -jc M.c8 -v target=target,ref=reference,margin=5 align.pl  

## Memory requirement
For analysis of human genome, 8 GB memory is enough.  
But for huge genome like as Wheat, at least 16GB memory is required. 32 GB is enough.
