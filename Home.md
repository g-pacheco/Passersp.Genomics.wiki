# _NLSparrow Genomics_ | Pipeline

#### **George Pacheco** [![Foo](https://github.com/g-pacheco/FeralPigeonGenomics/blob/main/FPG--Pipeline/FPG--GitHubAuxiliaryFiles/ORCIDGreenRoundIcon.png)](https://orcid.org/0000-0002-9367-6813)


> Documentation outlining the pipeline's workflow.  
> Please, contact **George Pacheco** ([george.pacheco@ibv.uio.no](mailto:george.pacheco@ibv.uio.no)) should any questions arise.
***

- Please navigate through the individual pages for detailed information on specific analyses.
- All scripts and downstream files are readily available from this repository.
- Be aware that the codes presented here were tailored to be used on our server, thus some level of adaptation is required when running these codes elsewhere.
#

### SNP Calling (ANGSD v0.941) ~

##### Gets a list of samples:

```
find /cluster/work/users/georgep/NLSparrow_PaleoMix/*.bam | grep -v "PDOM2022NLD0046M\|PDOM2022NLD0083F\|PDOM2022NLD0070M\|PDOM2022NLD0079M\|8L\|8M" > /cluster/work/users/georgep/NLSparrow_ANGSD/NLSparrow.BAMlist
```

> Sample Breakdown:

**Utrecht:** 16 OK 

**Garderen:** 2 

**Sales:** 10 OK

**Guglionesi:** 10 

**Crotone:** 10 

**Lesina:** 10 

**Chokpak:** 10 OK

**Target:** 01 OK  

**TOTAL:** 69 Samples 

##### Loads modules ~

```
module load angsd/0.940-GCC-11.2.0
module load pigz/2.7-GCCcore-11.3.0
module load BEDTools/2.30.0-GCC-11.3.0
module load BCFtools/1.15.1-GCC-11.3.0
module load Anaconda3/2022.10
conda activate /cluster/home/georgep/Software/Parallel
```

```
awk '$2 > 1000 {print $1}' /cluster/projects/nn9244k/sparrow/ref/house_sparrow_genome_assembly-18-11-14_masked.fasta.fai | grep -v "chrZ\|mtDNA" > /cluster/work/users/georgep/NLSparrow_Auxiliary/house_sparrow_genome_assembly-18-11-14_masked.OnlyAutosomes.list
```

```
awk '$2 > 1000 {print $1}' /cluster/projects/nn9244k/sparrow/ref/house_sparrow_genome_assembly-18-11-14_masked.fasta.fai | grep "chrZ" > /cluster/work/users/georgep/NLSparrow_Auxiliary/house_sparrow_genome_assembly-18-11-14_masked.OnlySexual.list
```

##### Runs _ANGSD_ (Global Depth) ~

```
N_IND=`cat /cluster/work/users/georgep/NLSparrow_ANGSD/NLSparrow.BAMlist | wc -l`
/cluster/home/georgep/Scripts/wrapper_angsd.sh -debug 2 -nThreads 2 -ref /cluster/projects/nn9244k/sparrow/ref/house_sparrow_genome_assembly-18-11-14_masked.fasta -rf /cluster/work/users/georgep/NLSparrow_Auxiliary/house_sparrow_genome_assembly-18-11-14_masked.OnlyAutosomes.list -bam /cluster/work/users/georgep/NLSparrow_ANGSD/NLSparrow.BAMlist -remove_bads 1 -uniqueOnly 1 -baq 1 -C 50 -minMapQ 30 -minQ 30 -minInd $((N_IND*90/100)) -maxDepth $((N_IND*1000)) -doCounts 1 -dumpCounts 2 -out /cluster/work/users/georgep/NLSparrow_ANGSD/NLSparrow_MinInd90.Autosomes.depth
```

> ##### Number of SITES: ,,

```
N_IND=`cat /cluster/work/users/georgep/NLSparrow_ANGSD/NLSparrow.BAMlist | wc -l`
/cluster/home/georgep/Scripts/wrapper_angsd.sh -debug 2 -nThreads 2 -ref /cluster/projects/nn9244k/sparrow/ref/house_sparrow_genome_assembly-18-11-14_masked.fasta -rf /cluster/work/users/georgep/NLSparrow_Auxiliary/house_sparrow_genome_assembly-18-11-14_masked.OnlySexual.list -bam /cluster/work/users/georgep/NLSparrow_ANGSD/NLSparrow.BAMlist -remove_bads 1 -uniqueOnly 1 -baq 1 -C 50 -minMapQ 30 -minQ 30 -minInd $((N_IND*90/100)) -maxDepth $((N_IND*1000)) -doCounts 1 -dumpCounts 2 -out /cluster/work/users/georgep/NLSparrow_ANGSD/NLSparrow_MinInd90.Sexual.depth
```

> ##### Number of SITES: ,,

##### Creates a `.mean` file containing the average `Global Depth` of each outputted `loci`:

```
zcat /cluster/work/users/georgep/NLSparrow_ANGSD/NLSparrow_MinInd90.depth.pos.gz | awk 'NR>1 {print $1"\t"$2-1"\t"$2"\t"$3}' | gzip > /cluster/work/users/georgep/NLSparrow_ANGSD/NLSparrow_MinInd90.GlobalDepth.gz
```

##### Subsets from this `.GlobalDepth` file:

```
NUM=100
zcat /cluster/work/users/georgep/NLSparrow_ANGSD/NLSparrow_MinInd90.GlobalDepth.gz | awk -v NUM=$NUM 'awk NR == 1 || NR % NUM == 0' | gzip > /cluster/work/users/georgep/NLSparrow_ANGSD/NLSparrow_MinInd90.GlobalDepth.Subset.gz
```

##### Runs _ANGSD_ (SNP Calling) ~

```
N_IND=`cat /cluster/work/users/georgep/NLSparrow_ANGSD/NLSparrow.BAMlist | wc -l`
/cluster/home/georgep/Scripts/wrapper_angsd.sh -debug 2 -nThreads 52 -ref /cluster/projects/nn9244k/sparrow/ref/house_sparrow_genome_assembly-18-11-14_masked.fasta -rf /cluster/work/users/georgep/NLSparrow_Auxiliary/house_sparrow_genome_assembly-18-11-14_masked.OnlyAutosomes.list -bam /cluster/work/users/georgep/NLSparrow_ANGSD/NLSparrow.BAMlist -remove_bads 1 -uniqueOnly 1 -baq 1 -C 50 -minMapQ 30 -minQ 30 -minInd $((N_IND*90/100)) -geno_minDepth 3 -setMaxDepth 640 -postCutoff 0.95 -SNP_pval 1e-6 -MinMaf 0.02 -doCounts 1 -dumpCounts 2 -GL 1 -doGlf 2 -doMajorMinor 1 -doMaf 1 -doPost 2 -doGeno 3 -doPlink 2 -doHaploCall 1 -out /cluster/work/users/georgep/NLSparrow_ANGSD/NLSparrow.MinInd90.Autosomes_SNPs
```

> ##### Number of SITES: 1,574,884

##### Gets Missing Data (_Genotype Likelihoods_):

```
N_SITES=`zcat /cluster/work/users/georgep/NLSparrow_ANGSD/NLSparrow_MinInd90_SNPs.beagle.gz | tail -n +2 | wc -l`
zcat /cluster/work/users/georgep/NLSparrow_ANGSD/NLSparrow_MinInd90_SNPs.beagle.gz | tail -n +2 | perl /cluster/home/georgep/Scripts/call_geno.pl --skip 3 | cut -f 4- | awk '{ for(i=1;i<=NF; i++){ if($i==-1)x[i]++} } END{ for(i=1;i<=NF; i++) print i"\t"x[i] }' | paste /cluster/work/users/georgep/NLSparrow_Auxiliary/NLSparrow.labels - | awk -v N_SITESawk="$N_SITES" '{print $1"\t"$3"\t"$3*100/N_SITESawk}' > /cluster/work/users/georgep/NLSparrow_Auxiliary/NLSparrow_MinInd90_SNPs.GL-MissingData.txt
```

##### Creates a `.bed` file containing only scaffolds longer than 500Kb:

```
awk '$2 >= 500000 {print $1"\t"0"\t"$2-1}' /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/BatchesTEST/resources/genome/passer_domesticus_YYY_1.fasta.fai > /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/BatchesTEST/passer_domesticus_YYY_1.CHRGreaterThan500Kb.bed
```

##### Runs _PCAone_:

```
/cluster/home/georgep/Software/PCAone/bin/PCAone --beagle /cluster/work/users/georgep/NLSparrow_ANGSD/NLSparrow_MinInd90_SNPs.beagle.gz --emu --threads 52 --verbose --out NLSparrow_MinInd90_SNPs_EMU
```


##### Creates a distance matrix using the `.beagle` file using [`ngsDist`](https://github.com/fgvieira/ngsDist):

```
/cluster/home/georgep/Software/ngsDist/ngsDist --n_threads 52 --geno /cluster/work/users/georgep/NLSparrow_ANGSD/NLSparrow.MinInd90.Autosomes_TMP_SNPs.beagle.gz --pairwise_del --seed 5 --probs --n_ind 465 --n_sites 482673 --labels /cluster/work/users/georgep/NLSparrow_Auxiliary/NLSparrow.labels --out /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/Analyses/NLSparrow_MDS/NLSparrow.MinInd90.Autosomes_TMP_SNPs.dist
```


##### Performs MDS using [`get_PCA.R`](https://github.com/layka-pacheco/FeralPigeonGenomics/blob/main/FPG--Pipeline/FPG--Scripts/get_PCA.R):

```
tail -n +3 /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/Analyses/NLSparrow_MDS/NLSparrow.MinInd90.Autosomes_TMP_SNPs.dist | Rscript --vanilla --slave /cluster/home/georgep/Scripts/get_PCA.R --no_header --data_symm -n 10 -m "mds" -o /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/Analyses/NLSparrow_MDS/NLSparrow.MinInd90.Autosomes_TMP_SNPs.mds
```

##### Gets a `.labels` file:

```
awk '{split($0,a,"/"); print a[10]}' /cluster/work/users/georgep/NLSparrow_ANGSD/NLSparrow.BAMlist | awk '{split($0,b,"."); print b[1]}' > /cluster/work/users/georgep/NLSparrow_Auxiliary/NLSparrow.labels
```

##### Gets a `.annot` file:

```
cat /cluster/work/users/georgep/NLSparrow_Auxiliary/NLSparrow.labels | awk '{split($0,a,"_"); print $1"\t"a[1]}' | awk '{split($2,b,"-"); print $1"\t"b[2]}' > /cluster/work/users/georgep/NLSparrow_Auxiliary/NLSparrow.annot
```

##### Runs [ngsAdmix--v32](http://www.popgen.dk/software/index.php/NgsAdmix) on the `.beagle` file using the [`wrapper_ngsAdmix`](https://github.com/g-pacheco/FeralPigeonGenomics/blob/main/FPG--Pipeline/FPG--Scripts/wrapper_ngsAdmix.sh):

```
module load ngsadmix/
```

```
export N_REP=100

for K in `seq -w 2 6`
do 
    echo NGSADMIX_BIN=/cluster/home/georgep/Software/ngsAdmix/NGSadmix /cluster/home/georgep/Scripts/wrapper_ngsAdmix.sh -P 52 -debug 1 -likes /cluster/work/users/georgep/NLSparrow_ANGSD/NLSparrow_MinInd90_SNPs.beagle.gz -K $K -minMaf 0 -tol 1e-6 -tolLike50 1e-3 -maxiter 10000 -o /cluster/work/users/georgep/NLSparrow_ngsAdmix/NLSparrow_MinInd90_SNPs.${K}

done
```

##### Runs [evalAdmix--0.962](http://www.popgen.dk/software/index.php/EvalAdmix) on the `.beagle` file using the [`wrapper_ngsAdmix`](https://github.com/g-pacheco/FeralPigeonGenomics/blob/main/FPG--Pipeline/FPG--Scripts/wrapper_ngsAdmix.sh):


```
for K in `seq -w 2 7`
do
    /cluster/home/georgep/Software/evalAdmix/evalAdmix -beagle /cluster/work/users/georgep/NLSparrow_ANGSD/NLSparrow_MinInd90_SNPs.beagle.gz -fname /cluster/work/users/georgep/NLSparrow_ngsAdmix/NLSparrow_MinInd90_SNPs.${K}.fopt.gz -qname /cluster/work/users/georgep/NLSparrow_ngsAdmix/NLSparrow_MinInd90_SNPs.${K}.qopt -minMaf 0 -o /cluster/work/users/georgep/NLSparrow_ngsAdmix/NLSparrow_MinInd90_SNPs.${K}.corres -P 52

done
```

### Pairwise Fst (ANGSD v0.941) ~

##### Gets lists of samples:

```
POP=("Lesina" "Guglionesi" "FR0" "PI22NLD0001M" "PD22NLD0")

for query in ${POP[*]}
do 
    grep ${query} /cluster/work/users/georgep/NLSparrow_ANGSD/NLSparrow.BAMlist > /cluster/work/users/georgep/NLSparrow_Fst/NLSparrow_${query}-Fst.BAMlist

done

mv /cluster/work/users/georgep/NLSparrow_Fst/NLSparrow_FR0-Fst.BAMlist /cluster/work/users/georgep/NLSparrow_Fst/NLSparrow_Sales-Fst.BAMlist
mv /cluster/work/users/georgep/NLSparrow_Fst/NLSparrow_PI22NLD0001M-Fst.BAMlist /cluster/work/users/georgep/NLSparrow_Fst/NLSparrow_Target-Fst.BAMlist
mv /cluster/work/users/georgep/NLSparrow_Fst/NLSparrow_PD22NLD0-Fst.BAMlist /cluster/work/users/georgep/NLSparrow_Fst/NLSparrow_Companion-Fst.BAMlist
```

##### Runs ANGSD under `-doSaf`:

> Guglionesi

```
N_IND=`cat /cluster/work/users/georgep/NLSparrow_Fst/NLSparrow_Guglionesi-Fst.BAMlist | wc -l`

/cluster/home/georgep/Scripts/wrapper_angsd.sh -debug 2 -nThreads 52 -ref /cluster/projects/nn9244k/sparrow/ref/house_sparrow_genome_assembly-18-11-14_masked.fasta -anc /cluster/projects/nn9244k/sparrow/ref/house_sparrow_genome_assembly-18-11-14_masked.fasta -bam /cluster/work/users/georgep/NLSparrow_Fst/NLSparrow_Guglionesi-Fst.BAMlist -remove_bads 1 -uniqueOnly 1 -baq 1 -C 50 -minMapQ 30 -minQ 30 -minInd $((N_IND*90/100)) -GL 1 -doSaf 1 -out /cluster/work/users/georgep/NLSparrow_Fst/NLSparrow_Guglionesi_MinInd90
```

> Sales

```
N_IND=`cat /cluster/work/users/georgep/NLSparrow_ANGSD/NLSparrow_Sales-Fst.BAMlist | wc -l`

/cluster/home/georgep/Scripts/wrapper_angsd.sh -debug 2 -nThreads 52 -ref /cluster/projects/nn9244k/sparrow/ref/house_sparrow_genome_assembly-18-11-14_masked.fasta -anc /cluster/projects/nn9244k/sparrow/ref/house_sparrow_genome_assembly-18-11-14_masked.fasta -bam /cluster/work/users/georgep/NLSparrow_Fst/NLSparrow_Sales-Fst.BAMlist -remove_bads 1 -uniqueOnly 1 -baq 1 -C 50 -minMapQ 30 -minQ 30 -minInd $((N_IND*90/100)) -GL 1 -doSaf 1 -out /cluster/work/users/georgep/NLSparrow_Fst/NLSparrow_Sales_MinInd90
```

> Target

```
N_IND=`cat /cluster/work/users/georgep/NLSparrow_ANGSD/NLSparrow_Target-Fst.BAMlist | wc -l`

/cluster/home/georgep/Scripts/wrapper_angsd.sh -debug 2 -nThreads 52 -ref /cluster/projects/nn9244k/sparrow/ref/house_sparrow_genome_assembly-18-11-14_masked.fasta -anc /cluster/projects/nn9244k/sparrow/ref/house_sparrow_genome_assembly-18-11-14_masked.fasta -bam /cluster/work/users/georgep/NLSparrow_Fst/NLSparrow_Target-Fst.BAMlist -remove_bads 1 -uniqueOnly 1 -baq 1 -C 50 -minMapQ 30 -minQ 30 -minInd $((N_IND*90/100)) -GL 1 -doSaf 1 -out /cluster/work/users/georgep/NLSparrow_Fst/NLSparrow_Target_MinInd90
```

> Companion

```
N_IND=`cat /cluster/work/users/georgep/NLSparrow_ANGSD/NLSparrow_Companion-Fst.BAMlist | wc -l`

/cluster/home/georgep/Scripts/wrapper_angsd.sh -debug 2 -nThreads 52 -ref /cluster/projects/nn9244k/sparrow/ref/house_sparrow_genome_assembly-18-11-14_masked.fasta -anc /cluster/projects/nn9244k/sparrow/ref/house_sparrow_genome_assembly-18-11-14_masked.fasta -bam /cluster/work/users/georgep/NLSparrow_Fst/NLSparrow_Companion-Fst.BAMlist -remove_bads 1 -uniqueOnly 1 -baq 1 -C 50 -minMapQ 30 -minQ 30 -minInd $((N_IND*90/100)) -GL 1 -doSaf 1 -out /cluster/work/users/georgep/NLSparrow_Fst/NLSparrow_Companion_MinInd90
```

> Lesina

```
N_IND=`cat /cluster/work/users/georgep/NLSparrow_Fst/NLSparrow_Lesina-Fst.BAMlist | wc -l`

/cluster/home/georgep/Scripts/wrapper_angsd.sh -debug 2 -nThreads 52 -ref /cluster/projects/nn9244k/sparrow/ref/house_sparrow_genome_assembly-18-11-14_masked.fasta -anc /cluster/projects/nn9244k/sparrow/ref/house_sparrow_genome_assembly-18-11-14_masked.fasta -bam /cluster/work/users/georgep/NLSparrow_Fst/NLSparrow_Lesina-Fst.BAMlist -remove_bads 1 -uniqueOnly 1 -baq 1 -C 50 -minMapQ 30 -minQ 30 -minInd $((N_IND*90/100)) -GL 1 -doSaf 1 -out /cluster/work/users/georgep/NLSparrow_Fst/NLSparrow_Lesina_MinInd90
```

##### Calculates Pairwise Fst table:

```
POP=("Guglionesi" "Sales" "Target")

for i1 in `seq 0 $((${#POP[@]}-2))`
do
    for i2 in `seq $((i1+1)) $((${#POP[@]}-1))`
    do
        pop1="NLSparrow_${POP[i1]}_MinInd90"
        pop2="NLSparrow_${POP[i2]}_MinInd90"
        N_SITES=`realSFS print $pop1.saf.idx $pop2.saf.idx | wc -l`
        echo -ne "${POP[i1]}\t${POP[i2]}\t$N_SITES\t"
        if [[ $N_SITES == 0 ]]; then
            echo "NA"
        else
            realSFS $pop1.saf.idx $pop2.saf.idx -fold 1 -P 52 > /cluster/work/users/georgep/NLSparrow_Fst/${POP[i1]}.${POP[i2]}.sfs
            realSFS fst index $pop1.saf.idx $pop2.saf.idx -sfs /cluster/work/users/georgep/NLSparrow_Fst/${POP[i1]}.${POP[i2]}.sfs -fold 1 -P 52 -fstout /cluster/work/users/georgep/NLSparrow_Fst/${POP[i1]}.${POP[i2]}
            realSFS fst stats /cluster/work/users/georgep/NLSparrow_Fst/${POP[i1]}.${POP[i2]}.fst.idx -P 52
        fi
    done
done > /cluster/work/users/georgep/NLSparrow_Fst/NLSparrow_MinInd90--Fst.tsv
```

##### Calculates Pairwise Fst per sliding window:

```
POP=("Guglionesi" "Sales" "Target")

for i1 in `seq 0 $((${#POP[@]}-2))`
do
    for i2 in `seq $((i1+1)) $((${#POP[@]}-1))`
    do
        pop1="${POP[i1]}"
        pop2="${POP[i2]}"
             realSFS fst stats2 /cluster/work/users/georgep/NLSparrow_Fst/${POP[i1]}.${POP[i2]}.fst.idx -win 5000 -step 1000 | cut -f 2- | tail -n +2 | awk '{print $1"\t"$1":"$2"\t"$2-3500"\t"$2"\t"$3"\t"$4}' | grep "chr" > /cluster/work/users/georgep/NLSparrow_Fst/NLSparrow_MinInd90_5K-1K_${POP[i1]}.${POP[i2]}--FstWindows.tsv 
    done
done
```

##### SNP Calling with GATK4:

```
gatk --java-options "-Xmx32g" HaplotypeCaller --input /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/Processing/SNPCalling/Oi.txt --reference /cluster/projects/nn9244k/sparrow/ref/house_sparrow_genome_assembly-18-11-14_masked.fasta --output NLSparrow.MinInd90.Autosomes_SNPs.bcf.gz
```

##### Converts .BAMs to .CRAMs:

```
module load SAMtools/1.17-GCC-12.2.0

samtools view -T /cluster/projects/nn9244k/sparrow/ref/house_sparrow_genome_assembly-18-11-14_masked.fasta -C -o /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/Processing/OUT/Crotone498.HouseSparrow_18-11-14_Masked.cram /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/Processing/OUT/Crotone498.HouseSparrow_18-11-14_Masked.bam
```

```
for query in Crotone501 Crotone502 Crotone505 Crotone510 Crotone512 Crotone514 Crotone517 Crotone518 FR041 FR044 FR046 FR048 FR049 FR050 FR051 FR061 FR063 FR064 Guglionesi_336 Guglionesi_426 Guglionesi_427 Guglionesi_428 Guglionesi_429 Guglionesi_431 Guglionesi_432 Guglionesi_433 Guglionesi_434 Guglionesi_435 KAZ14001 KAZ14003 KAZ14032 KAZ14035 KAZ14053 KAZ14054 KAZ14055 KAZ14057 KAZ14059 KAZ14061 Lesina_280 Lesina_281 Lesina_282 Lesina_285 Lesina_286 Lesina_287 Lesina_288 Lesina_289 Lesina_292 Lesina_295 PD22NLD0146F PD22NLD0147F PDOM2022NLD0041J PDOM2022NLD0042M PDOM2022NLD0043F PDOM2022NLD0044M PDOM2022NLD0045M PDOM2022NLD0046M PDOM2022NLD0047F PDOM2022NLD0048F PDOM2022NLD0062F PDOM2022NLD0072M PDOM2022NLD0078F PDOM2022NLD0080F PDOM2022NLD0081F PDOM2022NLD0082F PDOM2022NLD0083F PDOM2022NLD0084F PDOM2022NLD0107J PDOM2022NLD0108J PI22NLD0001M

do 

    samtools view -T /cluster/projects/nn9244k/sparrow/ref/house_sparrow_genome_assembly-18-11-14_masked.fasta -C -o /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/Processing/OUT/${query}.HouseSparrow_18-11-14_Masked.cram /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/Processing/OUT/${query}.HouseSparrow_18-11-14_Masked.bam

done
```

##### Filter VCF:

```

```

```
/cluster/home/georgep/Software/bcftools/bcftools view results/variants/germline/snv/AllSamples_haplotypecaller.raw.vcf.200K.gz -m2 -M2 -v snps | /cluster/home/georgep/Software/bcftools/bcftools filter -s LowQual -e 'QUAL<35' | /cluster/home/georgep/Software/bcftools/bcftools view -i 'MIN(FMT/DP)>3 | MIN(FMT/GQ)>15' | /cluster/home/georgep/Software/bcftools/bcftools view -e 'F_MISSING>0.1' | /cluster/home/georgep/Software/bcftools/bcftools view -q 0.02:minor | /cluster/home/georgep/Software/bcftools/bcftools query -H -f "%CHROM\t%POS\t%QUAL\t%FILTER\t%DP\n" | awk 'NR == 1 || $4 == "PASS"' | cut -f 1,2,5 | sed -r 's/# //g; s/\[[0-9]+\]//g; s/:GT//g' | wc -l less -S > results/variants/germline/snv/AllSamples_haplotypecaller.GlobalDepth.tsv
```

##### Subsets from this `.GlobalDepth` file:

```
NUM=200
cat results/variants/germline/snv/AllSamples_haplotypecaller.GlobalDepth.tsv | awk -v NUM=$NUM 'awk NR == 1 || NR % NUM == 0' | gzip > results/variants/germline/snv/AllSamples_haplotypecaller.GlobalDepth.Subset.gz
```

# Loads modules ~

```
module load GSL/2.7-GCC-12.2.0
module load pigz/2.7-GCCcore-11.3.0
```

##### Gets `.pos` file:

```
zcat /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/NLSparrow_SNPCalling/AllSamples_haplotypecaller.raw.vcf.Filtered.MAF20.mafs.gz | tail -n +2 | cut -f 1,2 > /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/NLSparrow_SNPCalling/AllSamples_haplotypecaller.raw.vcf.Filtered.MAF20.LD.pos
```

##### Calculates LD Using `ngsLD`:

```
/cluster/home/georgep/Software/ngsLD/ngsLD --n_threads 52 --geno /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/NLSparrow_SNPCalling/results/variants/germline/snv/AllSamples_haplotypecaller.raw.vcf.Fil tered.beagle.gz --probs --n_ind 71 --n_sites 3153456 --max_kb_dist 100 --pos /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/NLSparrow_SNPCalling/results/variants/germline/snv/AllSamples_haplotypecaller.raw.vcf.Filtered.LD.pos | pigz -p 52 > /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/Analyses/NLSparrow_ngsLD/AllSamples_haplotypecaller.raw.vcf.Filtered.LD.gz
```


##### LD Pruning Using `prune_graph`:

```
zcat /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/Analyses/NLSparrow_ngsLD/AllSamples_haplotypecaller.raw.vcf.Filtered.MAF20.LD.gz | /cluster/home/georgep/Software/prune_graph/target/release/prune_graph --n-threads 2 --weight-field "column_7" --weight-filter "column_3 <= 100000 && column_7 >= 0.2" --out /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/Analyses/NLSparrow_ngsLD/AllSamples_haplotypecaller.raw.vcf.Filtered.MAF20.pruneIN --out-excl /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/Analyses/NLSparrow_ngsLD/AllSamples_haplotypecaller.raw.vcf.Filtered.MAF20.pruneOUT
```

##### Corrects `.pruneIN` file:

```
sed -z 's/:/_/g' /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/Analyses/NLSparrow_ngsLD/AllSamples_haplotypecaller.raw.vcf.Filtered.MAF20.pruneIN > /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/Analyses/NLSparrow_ngsLD/AllSamples_haplotypecaller.raw.vcf.Filtered.MAF20.Corrected.pruneIN
```

##### Filters `.beagle` file based on `.pruneIN` file:

```
zcat /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/NLSparrow_SNPCalling/AllSamples_haplotypecaller.raw.vcf.Filtered.MAF20.beagle.gz | awk 'NR==FNR{x[$1]++} NR!=FNR && (FNR == 1 || x[$1]){print}' /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/Analyses/NLSparrow_ngsLD/AllSamples_haplotypecaller.raw.vcf.Filtered.MAF20.Corrected.pruneIN - | pigz -p 2 > /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/NLSparrow_SNPCalling/AllSamples_haplotypecaller.raw.vcf.Filtered.MAF20.Pruned.beagle.gz
```

##### Creates `.PruneIN.pos` file:

```
sed -z 's/\t/_/g' /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/NLSparrow_SNPCalling/results/variants/germline/snv/AllSamples_haplotypecaller.raw.vcf.Filtered.LD.pos | awk 'NR==FNR{x[$1]++} NR!=FNR && (FNR == 1 || x[$1]){print}' /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/Analyses/NLSparrow_ngsLD/AllSamples_haplotypecaller.raw.vcf.FilteredUp.Corrected.LD.pruneIN - | sed -z 's/_/\t/g' > /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/Analyses/NLSparrow_ngsLD/AllSamples_haplotypecaller.raw.vcf.FilteredUp.Corrected.LD.pruneIN.pos
```

##### Calculates LD Using `ngsLD`:

```
/cluster/home/georgep/Software/ngsLD/ngsLD --n_threads 52 --geno /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/NLSparrow_SNPCalling/AllSamples_haplotypecaller.raw.vcf.FilteredUp.Weight2.Pruned.beagle.gz --probs --n_ind 71 --n_sites 218124 --max_kb_dist 100 --pos /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/Analyses/NLSparrow_ngsLD/AllSamples_haplotypecaller.raw.vcf.FilteredUp.Corrected.LD.pruneIN.pos | pigz -p 52 > /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/Analyses/NLSparrow_ngsLD/AllSamples_haplotypecaller.raw.vcf.FilteredUp.Weight2.Pruned.LD.gz
```


```
zcat AllSamples_haplotypecaller.raw.vcf.FilteredUp.LD.gz | awk 'NR==FNR{x[$1]++} NR!=FNR && (FNR == 1 || x[$1]){print}' /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/Analyses/NLSparrow_ngsLD/AllSamples_haplotypecaller.raw.vcf.FilteredUp.LD.pruneIN - | less -S  
```

##### Filters `.beagle` file based on `.pruneIN` file:

```
zcat /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/NLSparrow_SNPCalling/AllSamples_haplotypecaller.raw.vcf.FilteredUp.beagle.gz | awk 'NR==FNR{x[$1]++} NR!=FNR && (FNR == 1 || x[$1]){print}' /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/Analyses/NLSparrow_ngsLD/AllSamples_haplotypecaller.raw.vcf.FilteredUp.Corrected.LD.pruneIN - | pigz -p 2 > /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/NLSparrow_SNPCalling/AllSamples_haplotypecaller.raw.vcf.FilteredUp.Weight2.Pruned.beagle.gz
```

```
/cluster/home/georgep/Software/ngsLD/ngsLD --n_threads 2 \
--geno /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/NLSparrow_SNPCalling/AllSamples_haplotypecaller.raw.vcf.FilteredUp.Weight2.Pruned.beagle.gz \
--probs --n_ind 71 --n_sites 218124 --max_kb_dist 100 \
--pos /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/Analyses/NLSparrow_ngsLD/AllSamples_haplotypecaller.raw.vcf.FilteredUp.Corrected.LD.pruneIN.pos | \
pigz -p 52 > /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/Analyses/NLSparrow_ngsLD/AllSamples_haplotypecaller.raw.vcf.FilteredUp.Weight2.Pruned.beagle.gz
```

##### Filters `.beagle` file for `Autosomes` chromosomes::

```
zcat AllSamples_haplotypecaller.raw.vcf.Filtered.MAF20.Pruned.beagle.gz | awk 'NR==FNR{x[$1]++} NR!=FNR && (FNR == 1 || x[$1]){print}' /cluster/work/users/georgep/NLSparrow_Auxiliary/house_sparrow_genome_assembly-18-11-14_masked.OnlyAutosomes.list - | pigz -p 2 > AllSamples_haplotypecaller.raw.vcf.Filtered.MAF20.Pruned.OnlyAutosomes.beagle.gz
```

```
zcat AllSamples_haplotypecaller.raw.vcf.Filtered.MAF20_OnlyPDOM2022NLD0046M.beagle.gz | awk 'NR==FNR{x[$1]++} NR!=FNR && (FNR == 1 || x[$1]){print}' /cluster/work/users/georgep/NLSparrow_Auxiliary/house_sparrow_genome_assembly-18-11-14_masked.OnlyAutosomes.list - | pigz -p 2 > AllSamples_haplotypecaller.raw.vcf.Filtered.MAF20_OnlyPDOM2022NLD0046M.OnlyAutosomes.beagle.gz
```

```
awk '$2 > 1000 {print $1}' /cluster/projects/nn9244k/sparrow/ref/house_sparrow_genome_assembly-18-11-14_masked.fasta.fai | grep -v "chrZ\|mtDNA" > /cluster/work/users/georgep/NLSparrow_Auxiliary/house_sparrow_genome_assembly-18-11-14_masked.OnlyAutosomes.list
```

```
awk '$2 > 1000 {print $1}' /cluster/projects/nn9244k/sparrow/ref/house_sparrow_genome_assembly-18-11-14_masked.fasta.fai | grep "chrZ" > /cluster/work/users/georgep/NLSparrow_Auxiliary/house_sparrow_genome_assembly-18-11-14_masked.OnlySexual.list
```


```
export N_REP=20

for K in `seq -w 2 8`
do 
    echo NGSADMIX_BIN=/cluster/home/georgep/Software/ngsAdmix/NGSadmix /cluster/home/georgep/Scripts/wrapper_ngsAdmix.sh -P 40 -debug 1 -likes /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/NLSparrow_SNPCalling/AllSamples_haplotypecaller.raw.vcf.Filtered.MAF20.OnlyAutosomes.beagle.gz -K $K -minMaf 0.1 -tol 1e-6 -tolLike50 1e-3 -maxiter 10000 -o /cluster/work/users/georgep/NLSparrow_ngsAdmix/AllSamples_haplotypecaller.raw.vcf.Filtered.MAF20.OnlyAutosomes.${K}

done
```