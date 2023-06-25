### Processing & Mapping (PaleoMix v1.3.8) ~

##### Loads modules ~

```
module --quiet purge
module --ignore-cache load PALEOMIX/1.3.8-foss-2022a
module load SAMtools/1.17-GCC-12.2.0
module load picard/3.0.0-Java-17
module load BWA/0.7.17-GCCcore-11.3.0
```

##### Sets work ~

```
paleomix bam dryrun --jar-root $EBROOTPICARD/ --temp-root /cluster/work/users/georgep/NLSparrow_PaleoMix/ \
--max-threads 42 --adapterremoval-max-threads 7 --bwa-max-threads 7 --log-level debug \
--log-file /cluster/work/users/georgep/NLSparrow_PaleoMix/NLSparrow_PaleoMix.log \
/cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/Processing/NLSparrow_PaleoMix.yaml \
--destination /cluster/work/users/georgep/NLSparrow_PaleoMix/
```

### SNP Calling (ANGSD v0.940) ~

##### Gets a list of samples:

```
find /cluster/work/users/georgep/NLSparrow_PaleoMix/*.bam > /cluster/work/users/georgep/NLSparrow_ANGSD/NLSparrow.BAMlist
```

##### Loads modules ~

```
module load angsd/0.940-GCC-11.2.0
module load pigz/2.7-GCCcore-11.3.0
module load BEDTools/2.30.0-GCC-11.3.0
module load BCFtools/1.15.1-GCC-11.3.0
module load Anaconda3/2022.10
conda activate /cluster/home/georgep/Software/Parallel
```

##### Runs _ANGSD_ (Global Depth) ~

```
N_IND=`cat /cluster/work/users/georgep/NLSparrow_ANGSD/NLSparrow.BAMlist | wc -l`
/cluster/home/georgep/Scripts/wrapper_angsd.sh -debug 2 -nThreads 2 -ref /cluster/projects/nn9244k/sparrow/ref/house_sparrow_genome_assembly-18-11-14_masked.fasta -bam /cluster/work/users/georgep/NLSparrow_ANGSD/NLSparrow.BAMlist -remove_bads 1 -uniqueOnly 1 -baq 1 -C 50 -minMapQ 30 -minQ 30 -minInd $((N_IND*90/100)) -maxDepth $((N_IND*1000)) -doCounts 1 -dumpCounts 2 -out /cluster/work/users/georgep/NLSparrow_ANGSD/NLSparrow_MinInd90.depth
```

> ##### Number of SITES: 899,586,775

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

