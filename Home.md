> Dates: 22-25.05.2023

## To Decide

- dataset - 1 or 2? 10X ideally
  - 10x PBMC ‘default’ and ‘small’ (both bundled with Seurat)
  - Integration (ATAC, Spatial, etc)
    - See: [SingleCellMultiModal](https://bioconductor.org/packages/release/data/experiment/vignettes/SingleCellMultiModal/inst/doc/scMultiome.html), this package has several vignettes, each dedicated to a different dataset
    - Another one: [WeberDivechaLCdata](https://bioconductor.org/packages/release/data/experiment/vignettes/WeberDivechaLCdata/inst/doc/WeberDivechaLCdata.html)

## Outline

### Day1 - Adrian

- Import data
  - Read10X
- Basic QC
  - iSEE
- Normalization
- Clustering + cluster QC

### Day2 - Katarzyna

- Embedding
- Integration (batch effects correction)
  - Harmony, kBET
  - [sctransform](https://satijalab.org/seurat/articles/sctransform_v2_vignette.html)

### Day3

- Cell annotation
  - See [this](https://www.singlecellcourse.org/single-cell-rna-seq-analysis-using-seurat.html#cell-type-annotation-using-singler)
- Differential Expression
  - Use some rather high threshold to speed-up
https://www.singlecellcourse.org/scrna-seq-dataset-integration.html 

### Day4

- Pseudotime and trajectory analysis



#### Left out?
- Spatial transcriptomics
- Velocity
