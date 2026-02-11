#Download zebrafish protein sequences 
```
curl -o zebrafish.1.protein.faa.gz -L https://osf.io/68mgf/download
```
Unzip the downloaded file
```
gunzip zebrafish.1.protein.faa.gz
```
Making file read, write and executable 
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
#!/bin/bash
#SBATCH --job-name=blstp_compare
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=kt91875@uga.edu
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=16
#SBATCH --mem=100G
#SBATCH --time=00:30:00
#SBATCH --output=blastp_mg_zfish.%j.out
#SBATCH --error=blastp_mg_zfish.%j.err

# Work in my project folder (where query + DB files are)
cd /scratch/kt91875/Exercise_1 || exit 1

module load BLAST+/2.14.1-gompi-2023a

# Quick checks
ls -lh mgProteome.fasta zebrafish1_protDB.pin || { echo "Missing query or DB"; exit 1; }

# Run BLASTP: mgProteome peptides vs Zebrafish protein DB
blastp \
  -query mgProteome.fasta \
  -db zebrafish1_protDB \
  -out mg_vs_zebrafish.tsv \
  -outfmt "6 qseqid sseqid pident length qstart qend sstart send evalue bitscore stitle" \
  -evalue 1e-5 \
  -max_target_seqs 5 \
  -num_threads 1
````
Discuss the results
```
head -n 20 mg_vs_zebrafish.tsv
wc -l mg_vs_zebrafish.tsv
```
E-value (smaller = stronger match)

Bitscore (higher = stronger)

% identity and alignment length (higher/longer = more convincing)

Run the same coimmand in diamind 
```

```







