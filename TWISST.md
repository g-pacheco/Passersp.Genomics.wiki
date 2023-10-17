##### Gets `.annot` file:

```
awk '{if ($1 ~ /FR0/ || /PD22NLD0146F/ || /PD22NLD0147F/ || /PDOM2022NLD0/) {$2 = "House"}
      else if ($1 ~ /Crotone/ || /Guglionesi/) {$2 = "Italian"}
      else if ($1 ~ /KAZ/ || /Lesina/) {$2 = "Spanish"}
      else {$2 = "Target"}
     print $0
}' /cluster/work/users/georgep/NLSparrow_Auxiliary/NLSparrow.labels > /cluster/work/users/georgep/NLSparrow_Auxiliary/NLSparrow.TWISST.annot
```

##### To phase data:

```
java -jar ${EBROOTBEAGLE}/beagle.jar gt=AllSamples_haplotypecaller.raw.vcf.Filtered.MAF20.CHR10.gz out=AllSamples_haplotypecaller.raw.vcf.Filtered.MAF20.CHR10.Phased.gz impute=true nthreads=12 window=10000 overlap=1000 gprobs=false
```

##### Gets `.geno` file:

```
module load Python/3.11.3-GCCcore-12.3.0
source /cluster/home/georgep/Software/twisst/TWISST/bin/activate
```

```
python /cluster/home/georgep/Scripts/parseVCF.py -i AllSamples_haplotypecaller.raw.vcf.Filtered.MAF20.CHR10.gz --skipIndels --minQual 30 | gzip > AllSamples_haplotypecaller.raw.vcf.Filtered.MAF20.CHR10.geno.gz
```

##### Generates phylogenies in sliding windows:

```
python /cluster/home/georgep/Scripts/phyml_sliding_windows.py --phyml /cluster/home/georgep/Software/phyml/src/phyml -T 4 -g AllSamples_haplotypecaller.raw.vcf.Filtered.MAF20.CHR10.geno.gz --prefix AllSamples_haplotypecaller.raw.vcf.Filtered.MAF20.CHR10.SW50 -w 50 --windType sites --model GTR --optimise n
```