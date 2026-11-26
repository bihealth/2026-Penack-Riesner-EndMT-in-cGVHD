# data/

- `cell_cycle_genes_mouse/g2m_genes_mouse.rds`, `s_genes_mouse.rds` — tracked
  in this repo. Mouse-ortholog gene lists for Seurat's `CellCycleScoring()`
  (S-phase / G2M-phase gene sets), used by `analysis/01_qc_and_integration.Rmd`.
  Each is just a character vector of gene symbols.

- `sobj_standard_colon_cd45_neg_d69_only.rds` — **not tracked** (too large for
  git). Download from the Zenodo/Figshare record linked in the top-level
  README and place it here (or point `SEURAT_OBJECT_DIR` at wherever you put
  it) before running `analysis/02_pseudotime_and_figures.Rmd`.

- CellBender `*_filtered_seurat.h5` matrices — **not tracked**. Download from
  the GEO record (see `docs/raw_data_processing.md`) and place them here (or
  point `CELLBENDER_DIR` at wherever you put them) before running
  `analysis/01_qc_and_integration.Rmd`.
