Load and run the program BLAST
```
module load BLAST+/2.14.1-gompi-2023a
```
Download zebrafish protein sequences 
```
curl -o zebrafish.1.protein.faa.gz -L https://osf.io/68mgf/download
```
Unzip the downloaded file
```
gunzip zebrafish.1.protein.faa.gz
```
making executable 
```
chmod 777 zebrafish.1.protein.faa.gz
```
Make a local protein blast database zebprot.sh from zebrafish protein fasta file
```
#!/bin/bash
#SBATCH --job-name=zebprotdb
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=kt91875@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=200gb
#SBATCH --time=00:30:00
#SBATCH --output=makeblastdb.%j.out
#SBATCH --error=makeblastdb.%j.err

cd /scratch/kt91875/Exercise_1 || exit 1

module load BLAST+/2.14.1-gompi-2023a

makeblastdb \
  -in zebrafish.1.protein.faa \
  -dbtype prot \
  -parse_seqids \
  -out zebrafish1_protDB \
  -title "Zebrafish protein DB (zebrafish.1.protein.faa)"

blastdbcmd -db zebrafish1_protDB -info
```
Copy the query file mgProteome.fasta file for further analysis
```
cp /work/pbgg8900/instructor_data/mgProteome.fasta
```
making the files read, write and executable 
```
chmod 777 mgProteome.fasta
```
BLASTp_compare.sh comparison file created 
````

````
Discuss the results
```
head -n 20 mg_vs_zebrafish.tsv
wc -l mg_vs_zebrafish.tsv

```

Run the same coimmand in diamind 
```

```







