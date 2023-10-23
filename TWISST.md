##### Gets `.annot` file:

```
awk '{if ($1 ~ /FR0/ || /PD22NLD0146F/ || /PD22NLD0147F/ || /PDOM2022NLD0/) {$2 = "House"}
      else if ($1 ~ /Crotone/ || /Guglionesi/) {$2 = "Italian"}
      else if ($1 ~ /KAZ/ || /Lesina/) {$2 = "Spanish"}
      else {$2 = "Target"}
     print $0
}' /cluster/work/users/georgep/NLSparrow_Auxiliary/NLSparrow.labels > /cluster/work/users/georgep/NLSparrow_Auxiliary/NLSparrow.TWISST.annot

awk '{split($0,a," "); print a[1]"_SAMPLE_A""\t"a[2]}' /cluster/work/users/georgep/NLSparrow_Auxiliary/NLSparrow.TWISST.annot > /cluster/work/users/georgep/NLSparrow_Auxiliary/NLSparrow.TWISST.annotA

sed -z 's/SAMPLE_A/SAMPLE_B/g' /cluster/work/users/georgep/NLSparrow_Auxiliary/NLSparrow.TWISST.annotA > /cluster/work/users/georgep/NLSparrow_Auxiliary/NLSparrow.TWISST.annotB

cat /cluster/work/users/georgep/NLSparrow_Auxiliary/NLSparrow.TWISST.annotA /cluster/work/users/georgep/NLSparrow_Auxiliary/NLSparrow.TWISST.annotB | sort -k 1,1h > /cluster/work/users/georgep/NLSparrow_Auxiliary/NLSparrow.TWISST.annot
```

##### To phase data:

```
java -jar ${EBROOTBEAGLE}/beagle.jar gt=AllSamples_haplotypecaller.raw.vcf.Filtered.MAF20.CHR10.gz out=AllSamples_haplotypecaller.raw.vcf.Filtered.MAF20.CHR10.Phased.gz impute=true nthreads=12 window=10000 overlap=1000 gprobs=false
```

```
# Enters directory ~
cd /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/NLSparrow_SNPCalling/
```

```
CHR=("chr1" "chr2" "chr3" "chr4" "chr5" "chr6" "chr7" "chr8" "chr9" "chr10" "chr11" "chr12" "chr13" "chr14" "chr15" "chr16" "chr17" "chr18" "chr19" "chr20" "chr21" "chr22" "chr23" "chr24" "chr25" "chr26" "chr27" "chr28" "chr1A")

for query in ${CHR[*]}
do
    shapeit4.2 --thread 12 --input AllSamples_haplotypecaller.raw.vcf.Filtered.MAF20.gz --region ${query} --window 0.5 --output /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/Analyses/NLSparrow_TWISST/AllSamples_haplotypecaller.raw.vcf.Filtered.MAF20.${query}.Phased

done
```

```
for query in ${CHR[*]}
do
    gzip --force AllSamples_haplotypecaller.raw.vcf.Filtered.MAF20.${query}.Phased > AllSamples_haplotypecaller.raw.vcf.Filtered.MAF20.${query}.Phased.gz

done
```

##### Gets `.geno` file:

```
module load Python/3.11.3-GCCcore-12.3.0
source /cluster/home/georgep/Software/twisst/TWISST/bin/activate
```

```
# Enters directory ~
cd /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/Analyses/NLSparrow_TWISST/
```

```
CHR=("chr1" "chr2" "chr3" "chr4" "chr5" "chr6" "chr7" "chr8" "chr9" "chr10" "chr11" "chr12" "chr13" "chr14" "chr15" "chr16" "chr17" "chr18" "chr19" "chr20" "chr21" "chr22" "chr23" "chr24" "chr25" "chr26" "chr27" "chr28" "chr1A")

for query in ${CHR[*]}
do
    python /cluster/home/georgep/Scripts/parseVCF.py -i AllSamples_haplotypecaller.raw.vcf.Filtered.MAF20.${query}.Phased.gz --skipIndels --minQual 30 | gzip > AllSamples_haplotypecaller.raw.vcf.Filtered.MAF20.${query}.Phased.geno.gz

done
```

##### Generates phylogenies in sliding windows:

```
CHR=("chr1" "chr1A" "chr2" "chr3" "chr4" "chr5" "chr6" "chr7" "chr8" "chr9" "chr10" "chr11" "chr12" "chr13" "chr14" "chr15" "chr16" "chr17" "chr18" "chr19" "chr20" "chr21" "chr22" "chr23" "chr24" "chr25" "chr26" "chr27" "chr28")

for query in ${CHR[*]}
do
    python /cluster/home/georgep/Scripts/phyml_sliding_windows.py --phyml /cluster/home/georgep/Software/phyml/src/phyml -T 12 -g AllSamples_haplotypecaller.raw.vcf.Filtered.MAF20.${query}.Phased.geno.gz --prefix AllSamples_haplotypecaller.raw.vcf.Filtered.MAF20.${query}.SW250 -w 250 --windType sites --model GTR --optimise n

done
```

```
CHR=("chr1" "chr1A" "chr2" "chr3" "chr4" "chr5" "chr6" "chr7" "chr8" "chr9" "chr10" "chr11" "chr12" "chr13" "chr14" "chr15" "chr17" "chr18" "chr19" "chr20" "chr21" "chr22" "chr23" "chr24" "chr26" "chr27" "chr28")

for query in ${CHR[*]}
do
    python /cluster/home/georgep/Software/twisst/twisst.py -t AllSamples_haplotypecaller.raw.vcf.Filtered.MAF20.${query}.Phased.SW250.trees.gz -w AllSamples_haplotypecaller.raw.vcf.Filtered.MAF20.${query}.Phased.SW250.Weights.csv.gz -g House -g Italian -g Spanish -g Target --groupsFile /cluster/work/users/georgep/NLSparrow_Auxiliary/NLSparrow.TWISST.annot

done
```

```
CHR=("chr1" "chr1A" "chr2" "chr3" "chr4" "chr5" "chr6" "chr7" "chr8" "chr9" "chr10" "chr11" "chr12" "chr13" "chr14" "chr15" "chr17" "chr18" "chr19" "chr20" "chr21" "chr22" "chr23" "chr24" "chr26" "chr27" "chr28")

for query in ${CHR[*]}
do
    mv AllSamples_haplotypecaller.raw.vcf.Filtered.MAF20.${query}.SW250.data.tsv AllSamples_haplotypecaller.raw.vcf.Filtered.MAF20.${query}.SW250.data.txt

done
```

##### The TWISST results were plotted using the Rscript below:

- [`NLSparrow--TWISST.R`](https://github.com/g-pacheco/NLSparrow/blob/main/NLSparrow--Pipeline/NLSparrow--Plots/NLSparrow--TWISST/NLSparrow--TWISST.R)
***