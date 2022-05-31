SnpEff analysis

Matt already has all the necessary genome database files we need to a data directory. So, just symbolically link to the vcf files.
```
mkdir 6_snpeff
cd 6_snpeff

ln -s ../5_variant_calling/SRR6922354_BR_SNP_filtered.vcf .
ln -s ../5_variant_calling/SRR6922354_BR_Indel_filtered.vcf .
```

Run SnpEff
```
java -jar /pickett_centaur/software/snpEff/snpEff.jar eff Solenopsis_invicta -csvStats SRR6922354_SNP_SnpEff.csv -s SRR6922354_SNP_SnpEff.html SRR6922354_BR_SNP_filtered.vcf > SRR6922354_SNP_snpEff.vcf
java -jar /pickett_centaur/software/snpEff/snpEff.jar eff Solenopsis_invicta -csvStats SRR6922354_Indel_SnpEff.csv -s SRR6922354_Indel_SnpEff.html SRR6922354_BR_Indel_filtered.vcf > SRR6922354_Indel_snpEff.vcf
```

Filter for features with a high impact
```
cat SRR6922354_SNP_snpEff.vcf | java -jar /pickett_centaur/software/snpEff/SnpSift.jar filter "ANN[0].IMPACT has 'HIGH'" > snpEffFiltered_high.vcf
# This returns none
```
Open up a new terminal and copy the html files to look at them
```
scp thamm1@centaur.ag.utk.edu:/pickett_shared/teaching/EPP531_May2022/analyses/thamm1-hw/6_snpeff/SRR\*.html .
```
In the html output, it seems to be missing some information. My guess is that it can only determine limited information because I only inputted my one sample. I also checked out the vcf file it outputs and it says the chromosome is not found for all of them. This is not the case for the input files.