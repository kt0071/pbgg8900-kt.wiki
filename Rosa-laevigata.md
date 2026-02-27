# Downloading SRA sequencing data on Sapelo2 (UGA GACRC) using SLURM + SRA Toolkit

This repo documents a reproducible workflow for downloading sequencing runs from NCBI SRA using a list of SRR accessions, converting `.sra` to FASTQ, compressing outputs, and resuming if a job ends early (time limit, failure, etc.).  
It is designed for use on Sapelo2 (UGA GACRC) with SLURM.

---

## 1) Background: What are SRR/SRA/FASTQ?

- **SRR**: a single sequencing run accession in NCBI SRA (example: `SRR29288224`).
- **SRA file (`.sra`)**: NCBI’s container format downloaded via `prefetch`.
- **FASTQ**: the standard raw-read format used for downstream analysis (QC, assembly, mapping).
- Paired-end datasets usually produce:
  - `SRRxxxx_1.fastq.gz` (Read 1)
  - `SRRxxxx_2.fastq.gz` (Read 2)

---

## 2) Inputs

### A) SRR list file
A plain text file containing **one SRR per line**:

`lists/rose_gen.txt`


### B) Software requirement
On Sapelo2:
- SLURM job scheduler (`sbatch`, `squeue`, `scontrol`)
- Module system (`module load ...`)
- SRA Toolkit module:
  - `SRA-Toolkit/3.2.0-gompi-2024a` (example)

---

## 3) Outputs (what files will be produced)

After the job completes, the working directory will contain:

### A) Downloaded SRA containers
Each SRR gets a folder:
- `SRR29288224/SRR29288224.sra`
- `SRR29286067/SRR29286067.sra`
- ...

### B) Converted read files (main results)
Usually paired-end:
- `SRR29288224_1.fastq.gz`
- `SRR29288224_2.fastq.gz`
- ...

### C) SLURM logs
- `slurm-<JOBID>.out` (standard output)
- `slurm-<JOBID>.err` (standard error; may include progress such as “spots read”, “reads written”)

---

## 4) The SLURM + Bash script (`scripts/rosedata.sh`)

This script:
1. Downloads `.sra` files using `prefetch` and a list of SRR IDs
2. Converts `.sra` → FASTQ using `fasterq-dump`
3. Compresses FASTQ to FASTQ.GZ with `gzip`

Key ideas:
- **Loop**: repeat the conversion steps once for each SRR in the list
- **Verification**: check whether a required file exists before conversion (`-f` test)

---

## 5) How to run on Sapelo2

### Go to your project directory (on Sapelo2)
Example:
```bash 
cd /scratch/<yourID>/path/to/rose
```

## Submit the job 
```
sbatch scripts/rosedata.sh
```
## Check the job status
``` 
squeue -u $USER(user means id)
```
## Inspect the logs
```
ls -lh slurm-*.out slurm-*.err
tail -n 50 slurm-<JOBID>.out
tail -n 50 slurm-<JOBID>.err
```
## Running batch script
```
sbatch scripts/rosedata.sh
```

## Notes on loop and verification 
```
while read -r SRR; do
  # commands run once per SRR
done < "$LIST"
```
```
if [[ ! -f "$SRAFILE" ]]; then
  echo "ERROR: Missing $SRAFILE"
  exit 1
fi
```
