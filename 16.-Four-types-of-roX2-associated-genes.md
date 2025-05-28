
![](https://raw.githubusercontent.com/ZhengmzLab/roX2-RDD-Data-Analysis-Strategy/main/pic/16.png)

To investigate the functional characteristics of roX2, the following steps were taken to define the different gene categories:

**Intra-genes**: From the initial set of 477 roX2-enriched merged-genes, 423 gene isoforms were selected as roX2 intra-gene. These genes were filtered based on the condition that the roX2 summit did not fall within their transcription start site (TSS) region, which was defined as TSS ± 250 bp.

**Inter-gene**: From the 455 roX2 intra-genes, 197 union-isoforms were generated for each gene by merging all the isoforms. These union-isoforms were then intersected with the anchors of roX2 RDD loops. The selected loops were annotated as inter-genes if one side anchor overlapped with the intra-genes and the other side anchor contained the transcription start site (TSS) point (1 pb) of a gene. This process resulted in the identification of 104 unique genes as inter-genes.

**Non-target**: The peaks from the RNAPII ChIA-PET library (8,504 peaks) and the roX2 RDD library (5,721 peaks) were filtered based on a threshold of -log10(P)≥5. The TSS points (1 pb) of the isoforms from the 1,371 RNAPII qualified peaks in chromosome X were selected, while the TSS points (1 pb) of the isoforms from the 2,010 roX2 qualified peaks in chromosome X were unselected. This process resulted in the identification of 287 roX2 non-targeted-genes.

**Control**: The RNAPII qualified peaks (8,504 peaks) were intersected with the gene bodies located in autosomes in the dm3 genome assembly. This intersection resulted in a total of 6,800 RNAPII targeted genes with 15,863 isoforms. From this set, 491 isoforms and their corresponding genes were randomly down-sampled to create the control-genes category.

By categorizing the genes into intra-genes, inter-genes, non-targeted-genes, and control-genes, the functional characteristics of roX2 and its interactions with other genes can be further investigated and compared.