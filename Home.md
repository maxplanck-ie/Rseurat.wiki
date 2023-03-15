> Dates: 22-25.05.2023

<!--
## Conceptual dependencies

Stuff that we'd need to have covered in previous courses (Rintro, Rdeseq2):

- ggplot2 & tidyverse
  - [patchwork](https://patchwork.data-imaginist.com/#basic-example), with the conceptual idea of infix operator represented as plus sign being defined for different classes...
- [Futureverse](https://futureverse.org/)'s `future.apply()` with plan 'multicore' ([relevant seurat vignette](https://satijalab.org/seurat/articles/future_vignette.html))
- Working with S4 classes & methods (we'll use a lot of these: [seurat-object](https://mojaveazure.github.io/seurat-object/reference/index.html))
- Theoretical knowledge?
  - Dimensional reduction (PCA, tSNE, UMAP)
  - Clustering (JackStraw, KNN, k-means)
  - Enrichment, and its variations. (Odds ratio, GSEA, Pathway Analysis.)
-->

## Outline

### Day1 - Adrian

- Sequencing Protocols
- Import data
  - Read10X
- Basic QC
  - iSEE and/ or scCustomize
  - shiny brushedplot
- Normalization
- Clustering + cluster QC

### Day2 - Adrian

- Embedding
- Enrichment (w/ PCA)
- DE (w/ DESeq2 + MAST)
  - Differential Expression
  - Use some rather high threshold to speed-up; [this](https://www.singlecellcourse.org/scrna-seq-dataset-integration.html)
- Enrichment (w/ DE)

### Day3 - Katarzyna

- Integration (batch effects correction)
  - Harmony, kBET
  - [sctransform](https://satijalab.org/seurat/articles/sctransform_v2_vignette.html)
  - maybe it's worth generating a pooled dataset like [this](https://satijalab.org/seurat/articles/merge_vignette.html)
- Cell annotation
  - See [this](https://www.singlecellcourse.org/single-cell-rna-seq-analysis-using-seurat.html#cell-type-annotation-using-singler)

### Day4 - Katarzyna

- extras from Day3
- Pseudotime and trajectory analysis

<!--
## To Decide

- dataset - 1 or 2? 10X ideally
  - 10x PBMC ‘4k’ and ‘4k_small’ (both bundled with Seurat)
    - [official site with other Ks](https://www.10xgenomics.com/resources/datasets?menu%5Bproducts.name%5D=Single%20Cell%20Gene%20Expression&query=&page=1&configure%5Bfacets%5D%5B0%5D=chemistryVersionAndThroughput&configure%5Bfacets%5D%5B1%5D=pipeline.version&configure%5BhitsPerPage%5D=500&configure%5BmaxValuesPerFacet%5D=1000)
  - Integration (ATAC, Spatial, etc)
    - See: [SingleCellMultiModal](https://bioconductor.org/packages/release/data/experiment/vignettes/SingleCellMultiModal/inst/doc/scMultiome.html), this package has several vignettes, each dedicated to a different dataset
    - Another one: [WeberDivechaLCdata](https://bioconductor.org/packages/release/data/experiment/vignettes/WeberDivechaLCdata/inst/doc/WeberDivechaLCdata.html)
- Are we covering any external functionality? [see wrappers](https://github.com/satijalab/seurat-wrappers)

## Left out?

- SeuratWrappers
- Spatial transcriptomics
- Velocity
-->