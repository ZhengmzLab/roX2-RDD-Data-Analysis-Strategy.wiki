

(1) Python (v.3.7.6) was used to implement data processing pipelines. [[ChIA-PIPE](https://github.com/TheJacksonLaboratory/ChIA-PIPE)](https://github.com/TheJacksonLaboratory/ChIA-PIPE) was utilized for RDD and ChIA-PET data, [[STAR (v.2.7.11a)](https://github.com/alexdobin/STAR)](https://github.com/alexdobin/STAR) and [[RSEM](https://github.com/deweylab/RSEM)](https://github.com/deweylab/RSEM) for RNA-seq, and [[ScSmOP](https://github.com/ZhengmzLab/ScSmOP)](https://github.com/ZhengmzLab/ScSmOP) for scAIR data.  

(2) Data visualization employed the [[BASIC Browser](https://github.com/TheJacksonLaboratory/basic-browser)](https://github.com/TheJacksonLaboratory/basic-browser) and [[Juicebox](https://github.com/aidenlab/Juicebox)](https://github.com/aidenlab/Juicebox), while data manipulation involved [[SAMtools (v.1.4)](http://samtools.sourceforge.net/)](http://samtools.sourceforge.net) and [[BEDTools (v.2.29.2)](https://bedtools.readthedocs.io/en/latest/index.html#)](https://bedtools.readthedocs.io/en/latest/index.html#).  

(3) Clustering analysis relied on R (v.4.1.1) packages: mclust (v.6.0.0) for GMM clustering, dbscan (v.1.1-11) for DBSCAN clustering, and NbClust (v.3.0.1) for estimating cluster numbers.  

(4) Data analysis and plots were generated using R packages such as ggplot2 (v.3.4.0), ggpubr (v.0.6.0), ggforce (v.0.4.1), reshape2 (v.1.4.4), GGally (v.2.1.2), dplyr (v.1.1.3), anndata (v0.7.5.6), Seurat (v4.3.0), SeuratDisk (v0.0.0.9021), and pheatmap (v.1.0.12).

(5) 3D model plots were created in R using the rgl (v.1.2.1) and plotly (v.4.10.2) packages.  

(6) [[Cytoscape (v.3.9.1)](https://cytoscape.org/)](https://cytoscape.org), along with [[CyFinder (v.2.1.1)](https://apps.cytoscape.org/apps/cyfinder)](https://apps.cytoscape.org/apps/cyfinder) app to count sub-networks, and the [[STRING (v.2.0.1)](https://apps.cytoscape.org/apps/stringapp)](https://apps.cytoscape.org/apps/stringapp) app to obtain gene associated protein structures.  

(7) Genomic annotation was performed using [[Homer (v4.10)](http://homer.ucsd.edu/homer)](http://homer.ucsd.edu/homer), motif analysis utilized [[MEME (v.5.5.4)](https://meme-suite.org/meme/tools/meme)](https://meme-suite.org/meme/tools/meme).  

(8) MS data processing employed [[MaxQuant (v.1.6.2.10)](https://www.maxquant.org/)](https://www.maxquant.org/). 

(9)  We utilized several R packages for conducting our tests: Two-sided Pearson correlation coefficients were calculated using the cor.test() function of the R base package stats and ggpair() function of the GGally package (v2.1.2). Two-sided Wilcoxon-Mann-Whitney tests were conducted using the wilcox.test() function from stats. Two-sided t-tests were performed to compare each pair of data using the t.test() function from the R package stats Two-sided multi-comparison Kruskal-Wallis test for genes is performed in each plots using stat_compare_means() function of R package ggpubr (v.0.6.0).

(10) We run R in RStudio (v.2021.09.0+351), and defaultly R packages were installed from [[CRAN](https://cran.r-project.org/)](https://cran.r-project.org).