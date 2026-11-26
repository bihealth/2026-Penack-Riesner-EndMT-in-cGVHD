# 2026-Penack-Riesner-EndMT-in-cGVHD

Code and documentation accompanying the scRNA-seq analysis in:

> Riesner K, et al. **Role of mesenchymal cells in cGvHD.** (manuscript in
> preparation). Corresponding author: Katarina Riesner
> (katarina.riesner@charite.de).

This repository documents the single-cell RNA-seq analysis behind **Figure 3**
and **Supplementary Figures 4 and 5**: an endothelial-to-mesenchymal transition
(EndMT) trajectory in colon CD45-negative cells, comparing a murine
allogeneic (cGVHD) vs. syngeneic haploidentical bone-marrow-transplant model
at day 69 post-transplant.

## Data availability

- **Raw and processed sequencing data**: deposited at NCBI GEO under
  accession **GSExxxxxx** (placeholder — update once assigned).
- **Seurat object** (post-QC, integrated; input to `analysis/02_pseudotime_and_figures.Rmd`,
  which reproduces Fig1/SFig1/suppl1-8 from it): `sobj_standard_colon_cd45_neg_d69_only.rds`,
  deposited on Zenodo/Figshare, DOI **TBD** (placeholder — update once
  minted).

## Repository contents

- `docs/raw_data_processing.md` — documentation (not re-runnable code) of how
  raw FASTQ reads were turned into the per-sample processed matrices
  deposited in GEO: Cell Ranger multi (10x Genomics Flex) → CellBender
  ambient-RNA removal.
- `analysis/01_qc_and_integration.Rmd` — QC, clustering and CCA integration of
  the two CellBender-corrected samples into `sobj_standard_colon_cd45_neg_d69_only.rds`
  (copy of `qc_penack_colon_cd45neg_20250911.Rmd`, with cluster-specific file
  paths replaced by a configurable `object_dir`/`cellbender_dir`).
- `analysis/02_pseudotime_and_figures.Rmd` — Acta2+/Pecam1+ subclustering,
  Slingshot/Monocle3 pseudotime trajectory analysis, and generation of
  Fig1.pdf, SFig1.pdf and suppl1-8.pdf (copy of `20250911_pseudotime.Rmd`,
  same path adjustment). Takes the Zenodo/Figshare-hosted RDS as input.
- `analysis/sample_table.txt`, `analysis/genes_ct_revised.tsv`,
  `analysis/20250911_sub_cluster_markers.csv` — small supporting data files
  the two notebooks above read directly (sample metadata, a curated
  cell-type marker gene list, and precomputed subcluster marker genes for
  one DotPlot panel).
- `data/cell_cycle_genes_mouse/` — mouse S-/G2M-phase gene lists used by
  `01_qc_and_integration.Rmd` for cell-cycle scoring (tracked; see
  `data/README.md`). The large Seurat object and CellBender matrices are
  *not* tracked — `data/README.md` says where to put them after downloading.

Large data files (`.rds` Seurat object, `.h5` CellBender matrices) are
intentionally **not** version-controlled here; they are retrieved from
Zenodo/Figshare and GEO as described above.

## Samples

Only 2 of the 14 samples in the underlying multiplexed 10x Genomics Flex
experiment are used in this manuscript:

| Sample | Group | Tissue | Timepoint |
|---|---|---|---|
| `d69_Colon_Cd45_neg_Syn_1` | syngeneic (control) | Colon, CD45- | day 69 |
| `d69_Colon_Cd45_neg_Allo_2` | allogeneic (cGVHD) | Colon, CD45- | day 69 |

(A day-116 colon CD45-negative pair was generated but excluded from this
analysis: "we saw no effect in pseudotime analysis".)

## Software versions

| Tool | Version |
|---|---|
| Cell Ranger multi | 8.0.1 |
| CellBender (`remove-background`) | 0.3.0 |
| Seurat (R) | 5.1.0 |
| Slingshot | 2.10.0 |
| Monocle3 | 1.3.1 |

Reference: mouse mm10 (`refdata-gex-mm10-2020-A`), Chromium Mouse
Transcriptome Probe Set v1.0.1.
