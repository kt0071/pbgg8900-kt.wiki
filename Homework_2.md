Load the program BLAST
```
module load BLAST+/2.14.1-gompi-2023a
```
Download zebrafish protein sequences 
```
curl -o zebrafish.1.protein.faa.gz -L https://osf.io/68mgf/download
```
unzip the downloaded file
```
gunzip zebrafish.1.protein.faa.gz
```
making executable 
```
chmod 777 zebrafish.1.protein.faa.gz
```
copy the mgProteome.fasta file for further analysis
```

```
making rwad write and executable 
```
chmod 777 
```
loading teh bast program 
```

```
Run the blast 
```

```
Discuss the results
```
head -n 20 mg_vs_zebrafish.tsv
wc -l mg_vs_zebrafish.tsv

```

Run the same coimmand in diamind 
```

```







