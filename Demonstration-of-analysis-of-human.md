```
git clone https://github.com/akiomiyao/ped.git
cd ped
perl qsub_mkref.pl hg38 # for computer cluster
# perl mkref.pl hg38 # for stand alone machine
perl download.pl ERR194146 # Father
perl download.pl ERR194147 # Mother
perl download.pl ERR194152 # Son
perl qsub_bidirectional.pl ERR194146 default hg38
perl qsub_bidirectional.pl ERR194147 default hg38
perl qsub_bidirectional.pl ERR194152 default hg38
# perl bidirectional.pl ERR194146 default hg38 # for stand alone machine
# perl bidirectional.pl ERR194147 default hg38 # for stand alone machine
# perl bidirectional.pl ERR194152 default hg38 # for stand alone machine

```