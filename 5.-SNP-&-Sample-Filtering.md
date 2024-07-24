> **SNP Filtering** performed with [VCFtools--v0.1.16](https://vcftools.sourceforge.net/man_latest.html).
***

#### Dataset I ~

##### Removes outgroup & related individuals ~

```
for query in Autosomes Allosome mtGenome

do

        vcftools --gzvcf results/variants/germline/snv/AllSamples_bcftools.raw.vcf.Filtered.${query}.gz \
        --remove-indv PDOM2022NLD0062F_SAMPLE --remove-indv PDOM2022NLD0084F_SAMPLE --remove-indv PDOM2022NLD0083F_SAMPLE \
        --remove-indv TreeSparrow_01_SAMPLE --remove-indv TreeSparrow_02_SAMPLE --remove-indv TreeSparrow_03_SAMPLE \
        --remove-indv TreeSparrow_04_SAMPLE --remove-indv TreeSparrow_05_SAMPLE --remove-indv TreeSparrow_06_SAMPLE \
        --remove-indv TreeSparrow_07_SAMPLE --remove-indv TreeSparrow_08_SAMPLE --remove-indv TreeSparrow_09_SAMPLE --remove-indv TreeSparrow_10_SAMPLE \
        --min-alleles 2 --max-alleles 2 --max-missing 0.95 \
        --recode --stdout | bgzip > results/variants/germline/snv/AllSamples_bcftools.raw.vcf.Filtered.${query}.NoKinship.NoTreeSparrow.gz
done
```

##### Converts .VCF files into .BEAGLE files ~

```
for query in Autosomes Allosome mtGenome
do
        angsd -doGlf 2 -doMaf 1 -domajorminor 1 -vcf-pl \
        results/variants/germline/snv/AllSamples_bcftools.raw.vcf.Filtered.${query}.NoKinship.NoTreeSparrow.gz \
        -out results/variants/germline/snv/AllSamples_bcftools.raw.vcf.Filtered.${query}.NoKinship.NoTreeSparrow
done
```

##### Filters .MAF files & .BEAGLE files based on MAF ~

```
for query in Autosomes Allosome mtGenome
do
        zcat results/variants/germline/snv/AllSamples_bcftools.raw.vcf.Filtered.${query}.NoKinship.NoTreeSparrow.mafs.gz | \
        awk 'NR == 1; NR > 1 && $5 >= 0.018 {print $0}' | pigz -p 2 > results/variants/germline/snv/AllSamples_bcftools.raw.vcf.Filtered.${query}.NoKinship.NoTreeSparrow.MAFfiltered.mafs.gz
done

for query in Autosomes Allosome mtGenome
do
        zcat results/variants/germline/snv/AllSamples_bcftools.raw.vcf.Filtered.${query}.NoKinship.NoTreeSparrow.mafs.gz | \
        tail -n +2 | awk '$5 >= 0.018 {print $1"_"$2}' > results/variants/germline/snv/AllSamples_bcftools.raw.vcf.Filtered.${query}.NoKinship.NoTreeSparrow.SNPsToKeep.list
done

for query in Autosomes Allosome mtGenome
do
        zcat results/variants/germline/snv/AllSamples_bcftools.raw.vcf.Filtered.${query}.NoKinship.NoTreeSparrow.beagle.gz | \
        awk 'NR==FNR{x[$1]++} NR!=FNR && (FNR == 1 || x[$1]){print}' results/variants/germline/snv/AllSamples_bcftools.raw.vcf.Filtered.${query}.NoKinship.NoTreeSparrow.SNPsToKeep.list - | pigz -p 2 > results/variants/germline/snv/AllSamples_bcftools.raw.vcf.Filtered.${query}.NoKi>
done
```

##### Gets .POS files ~

```
for query in Autosomes Allosome mtGenome
do
        zcat results/variants/germline/snv/AllSamples_bcftools.raw.vcf.Filtered.${query}.NoKinship.NoTreeSparrow.MAFfiltered.mafs.gz | \
        tail -n +2 | cut -f 1,2 > results/variants/germline/snv/AllSamples_bcftools.raw.vcf.Filtered.${query}.NoKinship.NoTreeSparrow.MAFfiltered.LD.pos
done
```

##### Calculates missing proportions ~

```
for query in Autosomes Allosome
do
       N_SITES=`zcat results/variants/germline/snv/AllSamples_bcftools.raw.vcf.Filtered.${query}.NoKinship.NoTreeSparrow.MAFfiltered.Pruned.beagle.gz | tail -n +2 | wc -l` 
       zcat results/variants/germline/snv/AllSamples_bcftools.raw.vcf.Filtered.${query}.NoKinship.NoTreeSparrow.MAFfiltered.Pruned.beagle.gz | tail -n +2 | perl /cluster/projects/nn10082k/Pacheco/Scripts/call_geno.pl --skip 3 | cut -f 4- | awk '{ for(i=1;i<=NF; i++){ if($i=>
done
```

#### Dataset II ~

##### Removes related individuals and Italian sparrows ~

```
for query in Autosomes Allosome

do

       vcftools --gzvcf results/variants/germline/snv/AllSamples_bcftools.raw.vcf.Filtered.${query}.gz \
       --remove-indv PDOM2022NLD0062F_SAMPLE --remove-indv PDOM2022NLD0084F_SAMPLE --remove-indv PDOM2022NLD0083F_SAMPLE \
       --remove-indv Crotone498_SAMPLE --remove-indv Crotone500_SAMPLE --remove-indv Crotone501_SAMPLE \
       --remove-indv Crotone502_SAMPLE --remove-indv Crotone505_SAMPLE --remove-indv Crotone510_SAMPLE \
       --remove-indv Crotone512_SAMPLE --remove-indv Crotone514_SAMPLE --remove-indv Crotone517_SAMPLE --remove-indv Crotone518_SAMPLE \
       --remove-indv Guglionesi_336_SAMPLE --remove-indv Guglionesi_426_SAMPLE --remove-indv Guglionesi_427_SAMPLE \
       --remove-indv Guglionesi_428_SAMPLE --remove-indv Guglionesi_429_SAMPLE --remove-indv Guglionesi_431_SAMPLE \
       --remove-indv Guglionesi_432_SAMPLE --remove-indv Guglionesi_433_SAMPLE --remove-indv Guglionesi_434_SAMPLE --remove-indv Guglionesi_435_SAMPLE \
       --min-alleles 2 --max-alleles 2 --max-missing 0.95 \
       --recode --stdout | bgzip > results/variants/germline/snv/AllSamples_bcftools.raw.vcf.Filtered.${query}.NoKinship.NoITA.WithTreeSparrow.gz
done
```

##### Converts .VCF files into .BEAGLE files ~

```
for query in Autosomes Allosome
do
        angsd -doGlf 2 -doMaf 1 -domajorminor 1 -vcf-pl \
        results/variants/germline/snv/AllSamples_bcftools.raw.vcf.Filtered.${query}.NoKinship.NoITA.WithTreeSparrow.gz \
        -out results/variants/germline/snv/AllSamples_bcftools.raw.vcf.Filtered.${query}.NoKinship.NoITA.WithTreeSparrow
done
```

##### Filters .MAF files & .BEAGLE files based on MAF ~

```
for query in Autosomes Allosome
do
        zcat results/variants/germline/snv/AllSamples_bcftools.raw.vcf.Filtered.${query}.NoKinship.NoITA.WithTreeSparrow.mafs.gz | \
        awk 'NR == 1; NR > 1 && $5 >= 0.018 {print $0}' | pigz -p 2 > results/variants/germline/snv/AllSamples_bcftools.raw.vcf.Filtered.${query}.NoKinship.NoITA.WithTreeSparrow.MAFfiltered.mafs.gz
done

for query in Autosomes Allosome
do
        zcat results/variants/germline/snv/AllSamples_bcftools.raw.vcf.Filtered.${query}.NoKinship.NoITA.WithTreeSparrow.mafs.gz | \
        tail -n +2 | awk '$5 >= 0.018 {print $1"_"$2}' > results/variants/germline/snv/AllSamples_bcftools.raw.vcf.Filtered.${query}.NoKinship.NoITA.WithTreeSparrow.SNPsToKeep.list
done

for query in Autosomes Allosome
do
        zcat results/variants/germline/snv/AllSamples_bcftools.raw.vcf.Filtered.${query}.NoKinship.NoITA.WithTreeSparrow.beagle.gz | \
        awk 'NR==FNR{x[$1]++} NR!=FNR && (FNR == 1 || x[$1]){print}' results/variants/germline/snv/AllSamples_bcftools.raw.vcf.Filtered.${query}.NoKinship.NoITA.WithTreeSparrow.SNPsToKeep.list - | pigz -p 2 > results/variants/germline/snv/AllSamples_bcftools.raw.vcf.Filtered.${query}.NoKinship.NoITA.WithTreeSparrow.MAFfiltered.beagle.gz
done
```

##### Gets .POS files ~

```
for query in Autosomes Allosome
do
        zcat results/variants/germline/snv/AllSamples_bcftools.raw.vcf.Filtered.${query}.NoKinship.NoITA.WithTreeSparrow.MAFfiltered.mafs.gz | \
        tail -n +2 | cut -f 1,2 > results/variants/germline/snv/AllSamples_bcftools.raw.vcf.Filtered.${query}.NoKinship.NoITA.WithTreeSparrow.MAFfiltered.LD.pos
done
```