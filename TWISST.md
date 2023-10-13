##### Gets `.annot` file:

```
awk '{if ($1 ~ /FR0/ || /PD22NLD0146F/ || /PD22NLD0147F/ || /PDOM2022NLD0/) {$2 = "House"}
      else if ($1 ~ /Crotone/ || /Guglionesi/) {$2 = "Italian"}
      else if ($1 ~ /KAZ/ || /Lesina/) {$2 = "Spanish"}
      else {$2 = "Target"}
     print $0
}' /cluster/work/users/georgep/NLSparrow_Auxiliary/NLSparrow.labels > /cluster/work/users/georgep/NLSparrow_Auxiliary/NLSparrow.TWISST.annot
```

