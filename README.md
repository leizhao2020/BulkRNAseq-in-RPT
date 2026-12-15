# BulkRNAseq-in-RPT

Evaluate the radiotoxicity between brain, liver and spinal cord.

RNA sequencing alignment of FASTQ files was done using STAR with quantification done using RSEM to create the count matrix. The count matrix was then imported into R and EdgeR was utilized for differential expression. Before differential expression filtering from the count matrix was done to exclude zero count genes (comparison specific), genes that were unassigned in the GEO mouse dataset, riken genes, pseudogenes, and novel/predicted genes. These gene sets for filtering were obtained from BiomaRt.For differential expression significance was considered for samples with P-value of less than .05 and adjusted P-value less than .01. DE on volcano plots is thresholded as above logfc >2.

Reference: PMID: 42080948