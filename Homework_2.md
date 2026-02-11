Important note:"I used ChatGPT as a learning aid to understand the BLAST/DIAMOND workflow, troubleshoot command syntax, and help organize the steps for this assignment. All commands were run by me on the cluster and the results were generated from my own outputs."

Download zebrafish protein sequences 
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
Tophits
```
From `mg_vs_zebrafish.tsv`, the strongest hits included:

MG_002 → DnaJ/Hsp40 family proteins
Best hit: DnaJ subfamily A member 2-like 49.153% identity, 59 aa alignment, E = 1.34e-09, bitscore = 60.1

MG_003 → DNA topoisomerase II proteins
Best hit: DNA topoisomerase 2-beta 27.571% identity, 671 aa alignment, E = 1.26e-34, bitscore = 142
Also matched DNA topoisomerase 2-alpha 25.649% identity, 616 aa alignment, E = 2.41e-31, bitscore = 132
```

Interpretation / Discussion
```
E-value indicates statistical significance (smaller is better).  
MG_003 has extremely low E-values (10⁻³⁴), supporting strong homology to zebrafish Topoisomerase II.
% identity + alignment length should be interpreted together.  
MG_003 has moderate identity (~27%) but very long alignments (616–671 aa), which strongly supports true homology.
MG_002 matches DnaJ/Hsp40 proteins over a shorter region (~59–64 aa), suggesting a conserved domain-level match within the DnaJ family.

E-value (smaller = stronger match)
Bitscore (higher = stronger)
% identity and alignment length (higher/longer = more convincing)
```
Run the same command in diamond 
Load Diamond 
```
ml DIAMOND/2.1.15-GCC-13.3.0
```
Make the diamond protein database 
```
diamond makedb --in zebrafish.1.protein.faa -d zebrafish1_diamondDB
ls -lh zebrafish1_diamondDB.dmnd

```
Run the diamond BLASTp comparison
```
diamond blastp \
  -q mgProteome.fasta \
  -d zebrafish1_diamondDB.dmnd \
  -o mg_vs_zebrafish_diamond.tsv \
  -f 6 qseqid sseqid pident length qstart qend sstart send evalue bitscore stitle \
  -e 1e-5 \
  -k 5 \
  -p 1
```
Overall difference in number of hits 
```
DIAMOND: 356 lines (mg_vs_zebrafish_diamond.tsv)

BLASTp: 695 lines (mg_vs_zebrafish.tsv)
it means that Blast is more sensitive than diamond and gives more hits. 
```
Top hits are consistent
```
MG_002 (DnaJ/Hsp40 family)
BLAST best hit: ~49.153% identity, ~59 aa, E ~1e-9
DIAMOND best hit: ~48.3% identity, 60 aa, E ~3.83e-10
Same protein family and same top zebrafish proteins.

MG_003 (DNA topoisomerase II beta/alpha)
BLAST: E ~1.26e-34, bitscore 142, length 671, ~27.6% identity
DIAMOND: E ~1.52e-33, bitscore 139, length 671, ~27.4% identity
Same top proteins, almost identical alignment length and identity; only small score/evalue differences.
```






