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




<html><head></head><body>
Metric | hic1 (Hifiasm_output1) | hic2 (Hifiasm_output2) | Notes
-- | -- | -- | --
Total scaffolds/contigs | 29 / 29 | 10 / 10 | Fewer contigs often means higher contiguity
Total assembly length | 1,649,276 bp (1.649 Mb) | 754,262 bp (0.754 Mb) | hic1 is larger (contains more sequence)
Gaps (N%) | 0.000% | 0.000% | No gaps reported
N50 / L50 | 56.192 Kbp / 9 | 133.287 Kbp / 2 | hic2 has higher N50 (more contiguous among its contigs)
N90 / L90 | 35.992 Kbp / 24 | 35.916 Kbp / 8 | Similar N90 lengths
Max contig/scaffold | 299.379 Kbp | 299.379 Kbp | Same maximum length
# scaffolds > 50 Kbp | 9 | 4 |  
% genome in >50 Kbp scaffolds | 51.83% | 71.73% | hic2 has a larger fraction in long scaffolds
GC content (mean ± stdev) | 0.3990 ± 0.0314 | 0.4214 ± 0.0526 | Reported by BBMap

</body></html>


Interpretation (what these numbers mean)

hic1 contains more total sequence (1.649 Mb) compared to hic2 (0.754 Mb).
This suggests hic1 includes more assembled content (or fewer filters removed).

hic2 is more contiguous in the sense that it has higher N50 (133.287 Kbp) and lower L50 (2) than hic1 (N50 56.192 Kbp, L50 9).
That means fewer contigs account for half of the assembly length.

Both assemblies have no gaps (0% N) and share the same maximum contig length (299.379 Kbp).

Raw stats.sh outputs (highlights)

Hifiasm_output1.bp.p_ctg.stats.txt (hic1)

Main genome scaffold total: 29

Main genome scaffold sequence total: 1.649 Mb

Main genome scaffold N/L50: 9 / 56.192 Kbp

Max scaffold length: 299.379 Kbp

GC: 0.3990 (stdev 0.0314)

Hifiasm_output2.bp.p_ctg.stats.txt (hic2)

Main genome scaffold total: 10

Main genome scaffold sequence total: 0.754 Mb

Main genome scaffold N/L50: 2 / 133.287 Kbp

Max scaffold length: 299.379 Kbp

GC: 0.4214 (stdev 0.0526)


---

### Quick note (so your write-up is accurate)
These totals (1.649 Mb and 0.754 Mb) are **very small** compared to a full rose genome (~500 Mb in the paper). So in your GitHub page, it may be worth adding one sentence like:

> “These `bp.p_ctg.fasta` files appear to be partial/filtered contig sets (not the full final genome assembly), so the sizes are much smaller than the final reference genome.”

If you want, paste the file names **exactly** and their sizes (`ls -lh Hifiasm_output_Hi-C.hic1.bp.p_ctg.fasta ...`) and I’ll add a clean explanation of what these files likely represent in your pipeline.




## Assembly statistics (hifiasm contigs only, without Hi-C scaffolding)

I computed assembly statistics for the **hifiasm-only contig assembly** (before Hi-C scaffolding) using BBMap `stats.sh`.

### Key results (hifiasm only)

| Metric | hifiasm-only assembly | Notes |
|---|---:|---|
| Total scaffolds/contigs | 36 / 36 | Each scaffold equals contig here (no gaps) |
| Total assembly length | 1,934,956 bp (1.935 Mb) | Total size of this contig set |
| Gaps (N%) | 0.000% | No gaps reported |
| N50 / L50 | 49.088 Kbp / 12 | 12 contigs contain 50% of total length |
| N90 / L90 | 35.916 Kbp / 30 | 30 contigs contain 90% of total length |
| Max contig/scaffold | 299.379 Kbp | Longest contig size |
| # scaffolds > 50 Kbp | 11 | |
| % genome in >50 Kbp scaffolds | 49.78% | Fraction of assembly in contigs >50 Kbp |
| GC content (mean ± stdev) | 0.3981 ± 0.0331 | Base composition summary |

### Interpretation

- This **hifiasm-only** assembly contains **36 contigs** totaling **~1.935 Mb** with **0% gaps**.
- The **N50 is 49.088 Kbp** (L50 = 12), meaning half of the assembly length is contained in the 12 longest contigs.
- The **maximum contig length** is **299.379 Kbp**.
- About **49.78%** of the assembly is contained in contigs longer than **50 Kbp**.

### Raw `stats.sh` highlights (hifiasm only)

- Main genome scaffold total: 36  
- Main genome scaffold sequence total: 1.935 Mb  
- Main genome scaffold N/L50: 12 / 49.088 Kbp  
- Main genome scaffold N/L90: 30 / 35.916 Kbp  
- Max scaffold length: 299.379 Kbp  
- GC: 0.3981 (stdev 0.0331)