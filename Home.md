<!--

## Answers to Polls

### 14_FirstSteps

* How many genes and cells does this dataset have?
- dim(pbmc.data)
+ 32738 genes, 2700 cells

* How many genes are not expressed in any cell?
- rowSums(pbmc.data) == 0 %>% sum()
+ 16104

* Which are the top 3 genes with the highest total count?
- rowSums(pbmc.data) %>% sort(decreasing = TRUE) %>% head(3)
+ MALAT1, TMSB4X, B2M

* In cell "AAATTCGATTCTCA-1", how many reads map to gene "ACTB"?
- pbmc.data["ACTB","AAATTCGATTCTCA-1"]
+ 10

* How many cells have less than 2000 counts?
- (colSums(pbmc.data) <= 2000) %>% sum()
+ 1025

* What's the current number of cells after this step?
- dim(pbmc)
+ 2638

* Which are the 3 most highly variable genes?
- VariableFeatures(pbmc) %>% head(3)
+ LYZ, S100A9, PPBP

* What's the variance of the gene `PYCARD`?
- HVFInfo(pbmc)["PYCARD",]
+ 5.05

* How many components should we choose to include?
+ 7

* Which is the default value of the parameter K?
+ k.param = 20

* How many clusters did we find?
pbmc$seurat_clusters %>% unique() %>% length()
9

### 16_UMAP

* Is t-SNE affected by the seed?
- Yes. And there's always one seed set because the algorithm is stochastic (the S in SNE!).

* (perplexity constraint) Is nrow(X) the number of genes or cells?
- nrow(X) is the number of cells ("observations" in the data matrix are in rows.) Meanwhile, each column of the data matrix is a variable (gene).

* Is UMAP affected more than t-SNE by the seed?
- t-SNE is more sensitive. UMAP's emphasis on global structure helps (a lot.)

* Would decreasing the number of PCs fed to the UMAP algorithm change our visualization? Would you say the results are 'better'?
- Yes, and it’s better with few PCs. That's why we look for a "sweet" spot with Elbow or JackStraw. The variability in each PC is a mixed proportion (not always 1:1) of relevant, biological variability or technical variability.

* Could you have the UMAP projection onto 3 axes instead of 2?
- All answers are correct, except for "no".

### 21_DE

* What would happen if we ran `FindVariableFeatures` after `ScaleData`?
- Nothing, the resulting list of genes would be the same. Data scaling is important for ML (e.g. dim reduc); the method(s) to finding variable features are more akin to 'classic' statistical modelling techniques (e.g. regression).

* What would happen if we skip `ScaleData`? Would PCA be affected?
- The resulting PCA has biases introduced by the absolute values of our count matrix. Genes with higher counts would rule the components, even if their variability is not big.

* Would it be any difference if we ran `FindNeighbors` and `FindClusters` but only after UMAP?
Depends! If we wanted to FindNeighbors using reduction='umap'.
The first option is incorrect in the context of single cell data and seurat processing pipeline.

* Given that genes used for clustering are the same genes tested for differential expression, Would you interpret the (adjusted) p-values without concerns?
Yeah. There's a bit of chicken-and-egg problem... but that's just how it is.

* Which marker gene is the most expressed in cluster 1 when comparing it to cluster 2?
 markers1v2 [max(markers1v2$avg_log2FC), ]
- S100A12 

* What would happen if we used `ident.1 = 2`, and `ident.2 = 1` instead?
- Average log2 Fold Change sign would swap (FC * -1)
- Explanation: The differences will be at Direction of Fold Changes: The log fold changes will have opposite signs. Genes upregulated in cluster 1 compared to cluster 2 in the first analysis will be downregulated in cluster 2 compared to cluster 1 in the second analysis, and vice versa. Hence, the interpretation of results will change.

* How would you extract the 'gene signature' of a given cluster? By DE testing with…
Any test, against the remaining clusters

## GO analysis

* Understand the format and interpret the output result.1.
- Look at result.1

* What is the most significantly enriched molecular function? which genes are the base for it?
- MHC Class II Protein Complex Binding (GO:0023026) represents the most significantly enriched molecular function. Genes involved are HLA-DMA;HLA-DRB5;HLA-DQA1;HLA-DRB1;HLA-DPA1

* Would you get the same result if you changed the number of marker genes in the input? Try it out.
- No. Changing the number of marker genes input for GO analysis will likely change the results. It can affect the identified GO terms' specificity, statistical significance, and overall biological interpretation.

## Batch Effects:
* Which sequencing technologies are retained in the subset dataset?
- unique(panc_sub@meta.data$tech)
- "celseq", "celseq2", and "smartseq2"

* How many cells were sequenced in each experiment?
- celseq (n = 335) , celseq2(n = 761), and smartseq2( n = 789)

* What is the name of the top DE gene?
- "LRRC75A-AS1", "LOC284889", "PDIA3P1", "HNRNPDL", "SMDT1", "PIGY+PYURF", "RPS14P3", "UQCC2", "CTSL", "LINC01420" 

* What is the new assay called?
- "integrated"

### Day 3

* Which cell population has the highest total counts?
- FetchData(ctrl, vars = c("seurat_annotations", "nCount_RNA")) %>% group_by(seurat_annotations) %>% summarize(total_counts = sum(nCount_RNA)) %>% arrange(desc(total_counts))
- CD14 Mono


* What amount of standard deviation does PC1 explain after sc-transform?
- Stdev(ctrl) or ctrl@reductions$pca@stdev
- 12.85

* What amount of standard deviation does the first PC explain after applying sc-transform to the stimulated dataset?
- Stdev(stim) or stim@reductions$pca@stdev
- 14.58



### Day 4

https://raw.githubusercontent.com/maxplanck-ie/Rseurat/2c6b71ebee73938a03f4287169b25721d87f9845/rmd/41_BrainIntegration_solutions.Rmd


-->