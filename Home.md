Welcome to the genome-analysis-vt26 wiki!

# Project plan

## Project purpose
This project will reanalyze data from [this study](https://pmc.ncbi.nlm.nih.gov/articles/PMC5699109/) on vancomycin-resistant _Enterococcus faecium_. The main goals are to construct the _E. Faecium_ genome from PacBio reads and to look into the differential expression of _E. Faecium_ genes in rich media vs heat-inactivated human serum.

## Data
Relevant data for this project include:
- PacBio subreads
- Raw RNA-seq data in BH media
- Raw RNA-seq data in Serum
- Trimmed RNA-seq data in BH media
- Trimmed RNA-seq data in Serum

## Workflow
### Basic steps
- Genome assembly with PacBio reads.
- Assembly evaluation.
- Structural and functional annotation.
- Synteny comparison with a closely related genome.
- Reads preprocessing: trimming + quality check (before and after)
- RNA-Seq reads alignment against the assembled genome.
- Differential expression analysis between rich medium and heat-inactivated serum
conditions.

### Pipeline
Step | Software | Input | Estimated Duration | Number of Cores | Output | Deadline
---- | -------- | ----- | ------------------ | --------------- | ------ | --------
Assembly | Canu | PacBio reads | 2.5h | 1 | Assembled Genome | 2026-04-16
Assembly Evaluation | Quast | Assembled Genome | 0.25h | 1 | Quality Report | 2026-04-21
Annotation | Prokka | Assembled Genome | 0.25h | 1 | Annotated Genome | 2026-04-22
Synteny Comparison | Blast | Annotated Genome, Reference Genome | 0.25h | 1 | Alignment Report | 2026-05-05
RNA Quality Check | FastQC | Raw RNA-seq | 0.25h | 1 | Initial Quality Report | 2026-05-08
RNA Trimming | Trimmomatic | Raw RNA-seq | 10.0h | 1 | Trimmed RNA-seq | 2026-05-08
Trimmed RNA Quality Check | FastQC | Trimmed RNA-seq | 0.25h | 1 | Final Quality Report | 2026-05-08
RNA alignment | BWA | Trimmed RNA-seq | 1.0h | 1 | Aligned RNA | 2026-05-11
Read Counts | Htseq | Aligned RNA | 7.0h | 1 | Read Counts Matrix | 2026-05-13
Differential Expression | Deseq2 | Read Counts Matrix | 0.25h | N/A | Differential Expression Report | 2026-05-19

### Additional steps (to plan and execute if time allows)
- Genome assembly with Illumina and Nanopore reads.
- Assembly evaluation (extra methods).
- Annotation refinement
- Plasmid identification.
- SNP calling.
- Evaluate antibiotic resistance potential.
- Identify essential genes for growth in human serum based on the Tn-Seq data analysis.

## Data management plan
- Update [[Work Log]] after completing tasks and after finishing work for the day
- GitHub organization:
  - README file in each folder
  - Folders for:
    - Code
    - Results
    - Analysis
  - Original data stored in UPPMAX
