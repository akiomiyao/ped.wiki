## Introduction  
Rice senses day length and switches to heading phase.  
*Japonica* rice, *e.g.* Nipponbare, heads early in short day condition.  
*Indica* rice, *e.g.* Kathalath, heads late. 
  
Dr. Ogiso-Tanaka selected F2 individuals showing early and late heading from the backcross imbread line (BIL-55) between Nipponbare and Kathalath. Fastq sequence data of bulked DNA from 'early' individuals and 'late' individuals are  
Early1: ftp://ftp.ddbj.nig.ac.jp/ddbj_database/dra/fastq/DRA004/DRA004492/DRX050903  
Early2: ftp://ftp.ddbj.nig.ac.jp/ddbj_database/dra/fastq/DRA004/DRA004492/DRX050904  
Late1: ftp://ftp.ddbj.nig.ac.jp/ddbj_database/dra/fastq/DRA004/DRA004492/DRX050905  
Late2: ftp://ftp.ddbj.nig.ac.jp/ddbj_database/dra/fastq/DRA004/DRA004492/DRX050906  
Late3: ftp://ftp.ddbj.nig.ac.jp/ddbj_database/dra/fastq/DRA004/DRA004492/DRX050907  
Late4: ftp://ftp.ddbj.nig.ac.jp/ddbj_database/dra/fastq/DRA004/DRA004492/DRX050908  

## Methods
1. In the ped directory,  
```
perl mkref.pl IRGSP1.0  
```
2. Download fastq files from the ftp site.
```
mkdir early
mkdir early/read
mkdir late
mkdir late/read
mv DRR056225_1.fastq.bz2 DRR056225_2.fastq.bz2 DRR056226_1.fastq.bz2 DRR056226_2.fastq.bz2 early/read
mv DRR056227_1.fastq.bz2 DRR056227_2.fastq.bz2 DRR056228_1.fastq.bz2 DRR056228_2.fastq.bz2 DRR056229_1.fastq.bz2 DRR056229_2.fastq.bz2 DRR056230_1.fastq.bz2 DRR056230_2.fastq.bz2 late/read
```   
3. Run the script of bidirectional method.  
```
perl ped.pl targert=early,control=late,ref=IRGSP1.0  
```
## Results
**The segment for early heading on short arm of chromosome 6 followed by the segment for late heading were detected.**  
The delta-SNP plot is https://akiomiyao.github.io/ped/delta.png   
Size of rice genome sequence is 373245519 bp. X-axis of the plot is 1000 pixels.  
The Y-axis shows difference of SNP counts (Late minus Early) per 373245 bp window (one pixel).  
The raw data of bidirectional method is https://tos.nias.affrc.go.jp/~miyao/ped/early.txt.gz  

## Reference
Ogiso-Tanaka E, Tanaka T, Tanaka K, Nonoue Y, Sasaki T, Fushimi E, Koide Y,
Okumoto Y, Yano M, Saito H. Detection of novel QTLs qDTH4.5 and qDTH6.3, which
confer late heading under short-day conditions, by SSR marker-based and QTL-seq
analysis. Breed Sci. 67(2):101-109 (2017).  
URL https://www.jstage.jst.go.jp/article/jsbbs/67/2/67_16096/_article  
DOI doi: 10.1270/jsbbs.16096.