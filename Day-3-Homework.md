Map Solenopsis reads to the reference genome with bwa

```
mkdir 2_bwa
cd 2_bwa
```
Make a new directory for the genome index and soft link the files
```
mkdir genome_index
cd genome_index
ln -s ../../../../reference_genome/Solenopsis_invicta/Solenopsis_invicta.UNIL_Sinv_3.0.dna.toplevel.fa* .
```
Back up one directory and soft link the single end sequence I was assigned.

```
cd ..
ln -s ../raw_data/SRR6922354_1.fastq .
```
load bwa
```
spack load bwa
```
and samtools
```
spack load samtools@1.9%gcc@8.4.1
```
Map reads with bwa. The reads are single-end. According to the bwa manual, if only one fastq file is provided, it just assumes it is a single-end dataset.
```
bwa mem -t 6 \
genome_index/Solenopsis_invicta.UNIL_Sinv_3.0.dna.toplevel.fa \
SRR6922354_1.fastq \
| samtools view -bSh \
| samtools sort  \
-@ 6 \
-o SRR6922354_sorted.bam
```
Run samtools flagsta
```
samtools flagstat SRR6922354_sorted.bam > SRR6922354_sorted.stats
```
look at the stats file
```
less SRR6922354_sorted.stats
```
Total # of reads (from fastqc): 1344896

Number of reads mapped (from line 5 of .stats file): 1323289

### Bonus
 Write a for loop that loops over the Solepnopsis read files and prints the name of the file, then the first line of each file. 
```
for file in /pickett_shared/teaching/EPP531_May2022/raw_data/Solenopsis_invicta/*.fastq
do
   base=$(basename $file)
   echo $base
   head -n 1 $file
done
```