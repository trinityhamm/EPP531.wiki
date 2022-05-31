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

In the html output, it seems to be missing some information. My guess is that it can only determine limited information because I only inputted my one sample. I also checked out the vcf file it outputs and it says the chromosome is not found for some of them. This is not the case for the input files.