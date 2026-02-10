# Codes for the exercise 1
```
ssh kt91875@teach.gacrc.uga.edu
```
Create a new directory
```
mkdir Exercise_1
```
dowload the fasta files
```
scp ./Fasta_1.txt.txt kt91875@txfer.gacrc.uga.edu://scratch/kt91875/Exercise_1
scp ./Fasta_2.txt.txt kt91875@txfer.gacrc.uga.edu://scratch/kt91875/Exercise_1
```
nano script for fasta sequences 
```
grep -c ">" Fasta_1.txt.txt
grep -c ">" Fasta_2.txt.txt
```
Run bash script 
```
bash fastaseq.sh
```






