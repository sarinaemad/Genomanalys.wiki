# Project Plan – Genome Analysis (1MB462)

This project plan is for the labs in the course **Genome analysis 1MB462** at Uppsala University where I will reproduce some of the analysis done by Zhang et al. in their research study *“RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum”* published in **BMC Genomics (2017)**.

## Goals

The aim of my project is to get familiar with and learn more about common bioinformatics tools used to analyse sequenced data by reproducing the research done by Zhang et al. on the vancomycin-resistant *Enterococcus faecium*. Obtaining a deeper understanding of bioinformatic methods and interpretation of their results is a focus. The goals of the project is to successfully perform the basic analysis for this paper along with two extra analyses by using the advised software tools in the student manual. The questions I want to be able to answer with my analysis is what genes could be potential targets for drug development against the *Enterococcus faecium*.

## Analysis and Time Frame

The time frame for my project is approximately **2 months** where I will perform all of the basic analysis along with two extra analyses during this project to be able to answer the questions and reach my goals. Below the analysis I'll perform are listed with deadlines, the bioinformatics tool I'll use, the data type along with the estimated time required for each task. Potential analyses that might take longer time (bottlenecks) could be creating the genome assemblies and the differential expression analysis since these analyses take a few hours, while the rest take less than an hour. The deadlines below are important since I can’t go further with the analysis before I have finished the preceding tasks.

| Deadline | Analysis/Process | Data Type | Software Tool | Estimated Time |
|----------|------------------|-----------|---------------|----------------|
| 7 Apr | Genome assembly with PacBio reads. | PacBio long reads | Canu | ~4.5 hours |
| 10 Apr | Assembly evaluation. | Assembled genome | Quast | <15 min |
| 13 Apr | Genome assembly with Illumina and Nanopore (extra methods) | Illumina short reads + Nanopore long reads | SPAdes | ~2 h |
| 16 Apr | Assembly evaluation (extra methods) | Assembled genome | MUMmerplot | <5 min |
| 20 Apr | Synteny comparison with a closely related genome. (Visualisation) | Assembled genome + reference genome | ACT | – |
| 25 Apr | Structural and functional annotation. | Assembled genome | Prokka | <5 min |
| 2 May | Reads preprocessing: trimming (before and after) | Illumina short reads | Trimmomatic | ~50 min per file |
| 2 May | Reads preprocessing: quality check (before and after) | Illumina short reads | FastQC | ~10 min |
| 9 May | RNA-Seq reads alignment against the assembled genome. | RNA-seq reads | BWA | Paired-end reads: ~30 min, Single reads: <15 min |
| 20 May | Differential expression analysis between rich medium and heat-inactivated serum conditions. | RNA-seq reads + gene expression data | HTseq | Paired-end reads: ~2-7 h, Single reads <10 min |

## Data Management Plan

In my directory, I will use different folders in order to organize my files. I'll have a main folder for this course called `Genomanalys` and then have several folders in it. For example, I'll separate code and data files by creating separate folders for them, and when needed, I’ll create more folders within those folders for example folders for metadata, raw data, and trimmed data. To organize my files, I will name them with informative and unique names using numbers followed by a descriptive label to ensure they are both alphanumerically ordered and easy to identify. I'll be using underscores to separate the numbers from the label and I will be consistent in the way I name my files for further clarity.

For the read files that are named as their SRA accessions, I will rename them with recognizable names to be able to identify them right away. However, since it is advised to keep raw data with their original names, I'll use symbolic links with recognizable names that will work as shortcuts to the original files.

Since I only have 32 GB on my home directory at UPPMAX, large data files such as FASTQ and SAM will be compressed. If I would be dealing with a software tool that cannot handle compressed files, these will be uncompressed.
