# Preprocessing of Illumina reads with FastQC and Trimmomatic

Illumina short read sequencing sometimes needs trimming and pre-processing since it can contain adapter contamination and low-quality bases near the 3' end of reads and poor quality reads. By pre-processing, for example trimming the reads, alignment accuracy and assembly quality can be improved. But before pre-processing, I needed to do a quality check to see if my reads actually contain contamination and sequencing artefacts. I did the quality check with FASTQC which is the suggested tool for quality control of high-throughput sequencing data. From the FASTQC result I realized that my Illumina reads are actually good to go and do not need any trimming. None of the two Illumina read files contained sequences that were flagged as poor quality and other measurements also indicated good quality, for example the sequences quality scores were high and they didn't contain any adapters and ambiguous bases. I've explained all FASTQC parameters in "Questions for higher grades" (question 3), since all of these were marked as approved by the software, I therefore skipped the trimming and moved on to creating the genome assembly. 

<img width="453" alt="Skärmavbild 2025-05-20 kl  17 43 31" src="https://github.com/user-attachments/assets/44d24fc2-d317-4cef-9eb8-1b3e82a3e78b" />

**Figure1.** Example of approved basic metrics done by FastQC

<img width="882" alt="Skärmavbild 2025-05-20 kl  17 44 44" src="https://github.com/user-attachments/assets/c9dcf18c-1454-42a8-93cb-0c97f8c4cd75" />

**Figure2.** Example of approved per base sequence quality done by FastQC

