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

```

# Rosa laevigata (Cherokee rose) – Downloading SRA datasets on Sapelo2 (UGA) and converting to FASTQ

This repository documents my complete workflow to reproduce the **data-download and conversion step** from the Rosa laevigata genome paper.  
I downloaded sequencing runs from NCBI SRA, converted `.sra` files to FASTQ/FASTQ.GZ on **Sapelo2** using **SLURM + SRA Toolkit**, handled time-limit failures, resumed incomplete downloads, and recorded which dataset produced paired FASTQs vs a single FASTQ.


## 1) Paper context (what I used from the paper)

The paper states that the sequencing data are deposited in **NCBI SRA** under a project accession, and include:
- Illumina short reads (genome sequencing)
- Hi-C sequencing data
- PacBio long-read sequencing (Sequel IIe)
- (RNA-seq exists in the paper too, but not included in my download list here)



## 2) Datasets downloaded (what is what)

I downloaded 3 datasets:

### Dataset A — Hi-C sequencing (Rosa laevigata)
- Platform: **ILLUMINA (NovaSeq 6000)**
- 335.8M spots, 100.8G bases, ~30.9Gb download
- Accession: **SRX24805347**
- Purpose in pipeline: **Hi-C scaffolding** (ordering/orienting contigs into chromosomes)

### Dataset B — Genome short-read sequencing (Rosa laevigata)
- Platform: **ILLUMINA (NovaSeq 6000)**
- 177M spots, 53.1G bases, ~16.6Gb download
- Accession: **SRX24803190**
- Purpose in pipeline: **k-mer genome survey + validation/polishing support**

### Dataset C — Genome long-read sequencing (Rosa laevigata)
- Platform: **PACBIO_SMRT (Sequel IIe)**
- 1.9M spots, 36.7G bases, ~26.4Gb download
- Accession: **SRX24803145**
- Purpose in pipeline: **primary genome assembly** (HiFi/SMRT long reads → contigs)


## 3) Why two datasets produced `_1/_2.fastq.gz` but one produced a single `.fastq.gz`

### Illumina NovaSeq (paired-end) → TWO FASTQ files
Illumina sequencing is commonly **paired-end**: each DNA fragment is read from both ends.
So tools produce:

- `SRRxxxx_1.fastq.gz` (Read 1)
- `SRRxxxx_2.fastq.gz` (Read 2)

This applies to **both**:
- Hi-C Illumina reads (still paired-end sequencing)
- Genome Illumina short reads

### PacBio SMRT (single-molecule long reads) → ONE FASTQ file
PacBio SMRT/HiFi reads come from **single DNA molecules** (long reads).  
There is no “read 1/read 2” concept like Illumina paired-end fragments. Therefore output is:

- `SRRxxxx.fastq.gz` (single file)

## Assembly statistics (BBMap `stats.sh`)

I calculated basic assembly statistics for two hifiasm outputs using BBMap `stats.sh`.

### Commands used
```bash
module load BBMap/39.19-GCC-13.3.0
stats.sh Hifiasm_output_Hi-C.hic1.bp.p_ctg.fasta threads=$SLURM_CPUS_PER_TASK usejni=t > Hifiasm_output1.bp.p_ctg.stats.txt
stats.sh Hifiasm_output_Hi-C.hic2.bp.p_ctg.fasta threads=$SLURM_CPUS_PER_TASK usejni=t > Hifiasm_output2.bp.p_ctg.stats.txt