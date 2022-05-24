## FastQC on Solenopsis invicta reads

I was assigned read: SRR6922354_1.fastq in `/pickett_shared/teaching/EPP531_May2022/raw_data/Solenopsis_invicta`

Make homework directory in the `/pickett_shared/teaching/EPP531_May2022/analyses` folder and a raw data folder within it:

```
mkdir thamm1-hw
cd thamm1-hw
mkdir raw_data
cd raw_data
```

symbolically link the fastqc file in the raw_data folder

```
ln -s ../../../raw_data/Solenopsis_invicta/SRR6922354* .
```

make a directory for running fastqc

```
cd ..
mkdir 1_fastqc
cd 1_fastqc
```

Load fastqc with Spack

```
spack load fastqc
```

Make a directory to store fastqc results

```
mkdir results
```
Run FastQC
```
fastqc -t 6 -o results ../raw_data/SRR6922354_1.fastq
```
Copy the results to the group fastqc folder
```
cd results
cp * /pickett_shared/teaching/EPP531_May2022/raw_data/Solenopsis_invicta/fastqc
```
