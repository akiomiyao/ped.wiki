## PED stops at sort command
In the case of running ped.pl, number of threads is too much.  
Because one thread opens 64 files or more for sorting sequences, 14 threads may be maximum for Linux with default settings.  
If ped.pl terminated abnormally and you find intermediate files for sorting, reducing number of threads to 8 or less is recommended. 

## PED doesn’t run on computer cluster
The script for launcher of qsub is for ‘Torque’ job scheduler.  
[Install of Torque](https://github.com/akiomiyao/ped/wiki/Install-of-Torque) may be informative.  

If your nodes of cluster can not find perl path, specify the perl path in qsub command.  
For example,  
qsub -S /usr/bin/perl -jc M.c8 -v target=target,ref=reference,margin=5 align.pl  

## Memory and disk requirement
For analysis of human genome, 8 GB memory is enough.  
The ped.pl makes huge numbers of intermediate files, keeping 1TB or more disk space is recommended for comparison of human sequence.  