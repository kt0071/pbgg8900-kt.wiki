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
## Batch script for downloading srr files and converting them to fastq and compressing fastq files 
```
#!/bin/bash
#SBATCH --job-name=rosedata
#SBATCH --partition=batch
#SBATCH --mail-type=FAIL,BEGIN,END
#SBATCH --mail-user=kt91875@uga.edu
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=120G
#SBATCH --time=24:00:00
#SBATCH --output=slurm-%j.out
#SBATCH --error=slurm-%j.err

set -euo pipefail

module purge
module load SRA-Toolkit/3.2.0-gompi-2024a

cd "$SLURM_SUBMIT_DIR"

LIST="rose_gen.txt"
THREADS="${SLURM_CPUS_PER_TASK}"

echo "Started: $(date)"
echo "Running in: $(pwd)"
echo "List file: $LIST"
echo "Threads: $THREADS"
echo

# 1) Download .sra for all SRRs in the list (no size limit)
prefetch --max-size u --option-file "$LIST" --output-directory .

echo
echo "Prefetch finished: $(date)"
echo "Now converting to FASTQ..."
echo

# 2) Convert each SRR to FASTQ (paired reads split into _1/_2)
while read -r SRR; do
  [[ -z "$SRR" ]] && continue

  echo "-----------------------------"
  echo "Converting: $SRR  ($(date))"

  SRAFILE="./$SRR/$SRR.sra"
  if [[ ! -f "$SRAFILE" ]]; then
    echo "ERROR: Missing $SRAFILE"
    exit 1
  fi

  # Convert
  fasterq-dump "$SRAFILE" \
    --split-files \
    --threads "$THREADS" \
    --outdir .

  # Compress FASTQ
  if ls "${SRR}"_*.fastq >/dev/null 2>&1; then
    gzip -f "${SRR}"_*.fastq
    ls -lh "${SRR}"_*.fastq.gz
  else
    echo "WARNING: No ${SRR}_*.fastq produced. Check logs."
  fi

done < "$LIST"
# Skip if already done
if [[ -f "${SRR}_1.fastq.gz" && -f "${SRR}_2.fastq.gz" ]]; then
  echo "SKIP (already have gz fastqs): $SRR"
  continue
fi
echo
echo "Finished: $(date)"
echo "Done."
```