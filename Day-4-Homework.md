Run assigned read set through GATK HaplotypeCaller process

Add read groups to the reads
```
mkdir 3_add_read_groups
cd 3_add_read_groups

# Soft link sorted bam files
ln -s ../2_bwa/*bam .

# Run this on your sample file to determine the readgroup
head -n1 ../raw_data/SRR6922354_1.fastq | cut -f 1 -d ' '

# load Java for picard tools
spack load /3gzrtef

#run picard tools
java -jar /pickett_centaur/software/picard-2.27.1/picard.jar \
                AddOrReplaceReadGroups \
                I=SRR6922354_sorted.bam \
                O=SRR6922354_read_groups.bam \
                RGSM=SRR6922354 \
                RGLB=SRR6922354 \
                RGPL=illumina \
                RGPU=@7_1206_12959_84594_forward/1
```
Make Alignment filtering directory
```
cd ..
mkdir 4_alignment_filter
cd 4_alignment_filter

# load samtools
spack load /r67soln

# Create a soft link to the bam file
ln -s ../3_add_read_groups/SRR6922354_read_groups.bam .

# Index the bam file
samtools index SRR6922354_read_groups.bam

# Soft link the reference genome
ln -s ../../../reference_genome/Solenopsis_invicta/Solenopsis_invicta.UNIL_Sinv_3.0.dna.toplevel.fa .

# don't remove and sort duplicates because it's single end reads
# Get alignment metrics
java -jar /pickett_centaur/software/picard-2.27.1/picard.jar CollectAlignmentSummaryMetrics \
        R=Solenopsis_invicta.UNIL_Sinv_3.0.dna.toplevel.fa \
        INPUT=SRR6922354_read_groups.bam \
        OUTPUT=SRR6922354_Alignment_metrics.txt
```
Variant Calling
```
cd ..
mkdir 5_variant_calling
cd 5_variant_calling/

# set up a new screen session
screen -S var_call_hw

# To load Java
spack load /3gzrtef

# To load Samtools
spack load /r67soln

# Soft link the bam file with the read groups and index file (not sorted and de-deduplicated)
ln -s ../4_alignment_filter/SRR6922354_read_groups.bam* .

# Soft link the reference genome
ln -s ../../../reference_genome/Solenopsis_invicta/Solenopsis_invicta.UNIL_Sinv_3.0.dna.toplevel.fa .

# Prepare reference genome for GATK
/pickett_centaur/software/gatk-4.2.6.1/gatk CreateSequenceDictionary -R Solenopsis_invicta.UNIL_Sinv_3.0.dna.toplevel.fa

samtools faidx Solenopsis_invicta.UNIL_Sinv_3.0.dna.toplevel.fa

# Call variants
/pickett_centaur/software/gatk-4.2.6.1/gatk HaplotypeCaller \
        -R Solenopsis_invicta.UNIL_Sinv_3.0.dna.toplevel.fa \
        -I SRR6922354_read_groups.bam \
        -O SRR6922354_Variant_raw.vcf
```

Extracting SNPs and Indels

```
/pickett_centaur/software/gatk-4.2.6.1/gatk SelectVariants \
        -R Solenopsis_invicta.UNIL_Sinv_3.0.dna.toplevel.fa \
        -V SRR6922354_Variant_raw.vcf \
        -select-type SNP \
        -O SRR6922354_SNP_raw.vcf


/pickett_centaur/software/gatk-4.2.6.1/gatk SelectVariants \
        -R Solenopsis_invicta.UNIL_Sinv_3.0.dna.toplevel.fa \
        -V SRR6922354_Variant_raw.vcf \
        -select-type INDEL \
        -O SRR6922354_Indel_raw.vcf
```

Filtering SNPs and Indels

```
/pickett_centaur/software/gatk-4.2.6.1/gatk VariantFiltration \
        -R Solenopsis_invicta.UNIL_Sinv_3.0.dna.toplevel.fa \
        -V SRR6922354_SNP_raw.vcf \
        -O SRR6922354_SNP_filtered.vcf \
        -filter-name "QD_filter" -filter "QD < 2.0" \
        -filter-name "FS_filter" -filter "FS > 60.0" \
        -filter-name "MQ_filter" -filter "MQ < 40.0" \
        -filter-name "SOR_filter" -filter "SOR > 4.0"


/pickett_centaur/software/gatk-4.2.6.1/gatk VariantFiltration \
        -R Solenopsis_invicta.UNIL_Sinv_3.0.dna.toplevel.fa \
        -V SRR6922354_Indel_raw.vcf \
        -O SRR6922354_Indel_filtered.vcf \
        -filter-name "QD_filter" -filter "QD < 2.0" \
        -filter-name "FS_filter" -filter "FS > 200.0" \
        -filter-name "SOR_filter" -filter "SOR > 10.0"
```

Remove Filtered Variants

```
/pickett_centaur/software/gatk-4.2.6.1/gatk SelectVariants \
        --exclude-filtered \
        -V SRR6922354_SNP_filtered.vcf \
        -O SRR6922354_BR_SNP_filtered.vcf

/pickett_centaur/software/gatk-4.2.6.1/gatk SelectVariants \
        --exclude-filtered \
        -V SRR6922354_Indel_filtered.vcf \
        -O SRR6922354_BR_Indel_filtered.vcf
```

Count the number of SNPs and Indels in the raw and filtered vcf files.
```
/pickett_centaur/software/gatk-4.2.6.1/gatk CountVariants \
        -V SRR6922354_SNP_raw.vcf

/pickett_centaur/software/gatk-4.2.6.1/gatk CountVariants \
        -V SRR6922354_BR_SNP_filtered.vcf

/pickett_centaur/software/gatk-4.2.6.1/gatk CountVariants \
        -V SRR6922354_Indel_raw.vcf

/pickett_centaur/software/gatk-4.2.6.1/gatk CountVariants \
        -V SRR6922354_BR_Indel_filtered.vcf
```

Those commands output "Tool returned:" at the end with the number of variants within the file.
* SNPs before filtering: 14736
* SNPs after filtering: 11347
* Indels before filtering: 2367
* Indels after filtering: 2358