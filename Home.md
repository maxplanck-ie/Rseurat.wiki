<!--

## Answers to Polls

### 14_FirstSteps

* How many genes and cells does this dataset have?
dim(pbmc.data)
32738 genes, 2700 cells

* How many genes are not expressed in any cell?
rowSums(pbmc.data) == 0 %>% sum()
16104

* Which are the top 3 genes with the highest total count?
rowSums(pbmc.data) %>% sort(decreasing = TRUE) %>% head(3)
MALAT1, TMSB4X, B2M

* In cell "AAATTCGATTCTCA-1", how many reads map to gene "ACTB"?
pbmc.data["ACTB","AAATTCGATTCTCA-1"]
10

* How many cells have less than 2000 counts?
(colSums(pbmc.data) <= 2000) %>% sum()
1025

* What's the current number of cells after this step?
dim(pbmc)
2638

* Which are the 3 most highly variable genes?
VariableFeatures(pbmc) %>% head(3)
LYZ, S100A9, PPBP

* What's the variance of the gene `PYCARD`?
HVFInfo(pbmc)["PYCARD",]
5.05

* How many components should we choose to include?
7

* Which is the default value of the parameter K?
?FindNeighbors
k.param = 20

* How many clusters did we find?
pbmc$seurat_clusters %>% unique() %>% length()
9

### 16_UMAP

* Is t-SNE affected by the seed?
Yes. And there's always one seed set because the algorithm is stochastic (the S in SNE!).

* (perplexity constraint) Is nrow(X) the number of genes or cells?
nrow(X) is the number of cells ("observations" in the data matrix are in rows.) Meanwhile, each column of the data matrix is a variable (gene).

* Is UMAP affected more than t-SNE by the seed?
t-SNE is more sensitive. UMAP emphasis on global structure helps (a lot.)

* Would decreasing the number of PCs fed to the UMAP algorithm change our visualization? Would you say the results are 'better'?
Yes, and it’s better with few PCs. That's why we look for a "sweet" spot with Elbow or JackStraw. The variability in each PC is a mixed proportion (not always 1:1) of relevant, biological variability or technical variability.

* Could you have the UMAP projection onto 3 axes instead of 2?
All answers are correct, except for "no".

### Day 2

- paste question here
  - paste correct answer here

### Day 3

- paste question here
  - paste correct answer here

### Day 4

- paste question here
  - paste correct answer here


-->