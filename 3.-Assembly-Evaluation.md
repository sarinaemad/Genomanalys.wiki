# Assembly evaluation of Pacbio assembly with Quast


To make sure that the genome assemblies I got from Canu and Spades are accurate enough, I will need to do assembly evaluations. There is no point of continuing any further analysis if the assemblies I'm working with are not good enough. To evaluate the assembly created by Canu I used the tool Quast which presents different evaluation measurements and statistics such as number of contigs, GC%, N50 etc. Since I don't have a reference genome, the Quast result is only based solely on contig structure and lengths and these are presented in table XX below. From the results I can conclude that there are 11 contigs where the largest contig is around 2.7 Mbp which corresponds to my conclusion from the analysis on the genome assembly. N50 and N75 results show that 50% and 75% of the total genome is contained in contigs equal to or longer than 2.7 Mbp and L50 and L75 also indicate that I only need one contig to reach 50% and 75% of the genome size and that one contig dominates the assembly. High value for N50/75 and low value for L50/75 is good which I believe my assembly has. The GC% is 37.76% which is close to the actual GC% of E.faecium (38.15%) and is reasonable. There are also no ambiguous bases, N value is 0, which is good and indicates that all bases could be confidently identified as A, G, T or C.  Overall the results from Quast implies that the genome assembly was of high quality and I'm satisfied to continue further analysis with it.

Below is some of the output from Quast showing the basic metrics.  

### QUAST Assembly Statistics (without reference)
 
| Metric                          | Value       |
|---------------------------------|-------------|
| # contigs                       | 11          |
| # contigs (≥ 0 bp)              | 11          |
| # contigs (≥ 1000 bp)           | 11          |
| # contigs (≥ 5000 bp)           | 11          |
| # contigs (≥ 10000 bp)          | 10          |
| # contigs (≥ 25000 bp)          | 4           |
| # contigs (≥ 50000 bp)          | 2           |
| Largest contig                 | 2,763,568 bp |
| Total length                   | 3,150,967 bp |
| Total length (≥ 0 bp)           | 3,150,967 bp |
| Total length (≥ 1000 bp)        | 3,150,967 bp |
| Total length (≥ 5000 bp)        | 3,150,967 bp |
| Total length (≥ 10000 bp)       | 3,143,728 bp |
| Total length (≥ 25000 bp)       | 3,049,142 bp |
| Total length (≥ 50000 bp)       | 2,979,690 bp |
| N50                             | 2,763,568 bp |
| N75                             | 2,763,568 bp |
| L50                             | 1           |
| L75                             | 1           |
| GC (%)                          | 37.76%      |
| # N's                           | 0           |
| # N's per 100 kbp               | 0           |

# Extra assembly evaluation with MUMmerplot 

Another extra analysis I chose to do was assembly evaluation with another method. I chose to do this with MUMmeplot generates an alignment dot-plot comparing two aligned assemblies. I compared the two genome assemblies I had generated from Canu and Spades with each other. The result from MUMmerplot was a diagonal line which indicates that the assemblies largely correspond to each other. There are no breaks in the line and there are no off-diagonal lines which implies that there are no structural differences and misassemblies. 

<img width="628" alt="Skärmavbild 2025-05-20 kl  17 51 07" src="https://github.com/user-attachments/assets/3031670b-ae5e-4ebd-a0e8-b6d700803b0e" />

Figure 1: Output from MUMmerplot showing that the different assemblies align perfectly

# Questions for higher grades


