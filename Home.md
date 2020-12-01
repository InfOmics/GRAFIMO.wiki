# Welcome to GRAFIMO wiki!

**In a hurry? Check out our [Quickstart](https://github.com/InfOmics/GRAFIMO/wiki/Quickstart) guide**

Regulatory proteins, such as Transcription Factors (TFs), are key genomic elements which promote or reduce the expression of genes by binding short, evolutionary conserved DNA sequences, often referred to as *motifs*. Mutations occurring in DNA motifs have been shown to have deleterious effects on the transcriptional landscape of the cell (Li & Ovcharenko, 2015; Guo *et al.*, 2018). The recent introduction of Genome Variation Graphs (VG) (Garrison *et al.*, 2018) allowed to represent in a single and efficient data-structure the genomic variation present within a population of individuals. 

GRAFIMO (GRAph-based Finding of Individual Motif Occurrences) is a command-line tool that extends the traditional Position Weight Matrix (PWM) scanning procedure to VGs. GRAFIMO can search the occurrences of a given PWM in many genomes in a single run, accounting for the effects that SNPs, indels and potentially any structural variation (handled by VG) have on found potential motif occurrences. As result, GRAFIMO produces a report containing the statistically significant motif candidates found, reporting their frequency within the haplotypes embedded in the scanned VG and if they contain genomic variants or belong to the reference genome sequence.

## Before you start
- [Required softwares and dependencies](https://github.com/InfOmics/GRAFIMO/wiki/Required-softwares-and-dependencies)
- [Install GRAFIMO via pip](https://github.com/InfOmics/GRAFIMO/wiki/install-GRAFIMO-via-pip)
- [Install GRAFIMO via source code](https://github.com/InfOmics/GRAFIMO/wiki/Install-GRAFIMO-via-source-code)
- [Install GRAFIMO via Bioconda](https://github.com/InfOmics/GRAFIMO/wiki/Install-GRAFIMO-via-Bioconda)
- [Use GRAFIMO via Docker](https://github.com/InfOmics/GRAFIMO/wiki/Use-GRAFIMO-via-Docker)

## Scanning VGs for motif occurrences with GRAFIMO
- [Single whole genome variation graph or a VG for each chromosome?](https://github.com/InfOmics/GRAFIMO/wiki/Single-whole-genome-variation-graph-or-a-VG-for-each-chromosome%3F)
- [Which file format for motifs?](https://github.com/InfOmics/GRAFIMO/wiki/Which-file-format-for-motifs%3F)
- [Searching motifs in genomes with a VG for each chromosome](https://github.com/InfOmics/GRAFIMO/wiki/Searching-motifs-in-genomes-with-a-VG-for-each-chromosome) (**suggested**)
- [Searching motifs in a single whole genome variation graph](https://github.com/InfOmics/GRAFIMO/wiki/Searching-motifs-in-a-single-whole-genome-variation-graph)

## Building VGs with GRAFIMO
- [How to build a genome VG with GRAFIMO](https://github.com/InfOmics/GRAFIMO/wiki/How-to-build-genome-VG-with-GRAFIMO)

## GRAFIMO results description
- [GRAFIMO output](https://github.com/InfOmics/GRAFIMO/wiki/GRAFIMO-output)


