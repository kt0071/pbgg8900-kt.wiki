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
