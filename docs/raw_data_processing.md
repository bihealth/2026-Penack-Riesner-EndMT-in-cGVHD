# Raw data processing (documentation only)

This document describes how the raw FASTQ files (deposited in GEO) were
turned into the per-sample processed count matrices (also deposited in GEO,
`*_filtered_seurat.h5`) that feed into `analysis/01_qc_and_integration.Rmd`.
It is a record of what was run on the institute's HPC cluster — it is **not**
meant to be re-executed by readers (it requires Cell Ranger, CellBender/GPU,
and cluster-local reference/probe-set files). Readers who want to reproduce
the manuscript's figures should start from the Seurat object on
Zenodo/Figshare and use the scripts in `analysis/`.

## 1. Sequencing

- **Assay**: 10x Genomics Chromium Fixed RNA Profiling (Flex) — probe-based
  scRNA-seq, not standard 3′ polyA-captured GEX.
- **Kit**: Chromium Next GEM Single Cell Fixed RNA Sample Preparation Kit
  (10x Genomics, PN-1000414) for fixation; Chromium GEM-X Flex Single Cell
  Gene Expression kit v2 for probe hybridization/barcoding/library
  construction.
- **Multiplexing**: 14 samples pooled into one physical library via probe
  barcodes BC001–BC014 (sample-to-barcode mapping below).
- **Sequencer**: Illumina (NovaSeq X-series instrument, serial `LH00253`),
  run `250110_LH00253_0192_A22V5KFLT3`, flow cell `22V5KFLT3`, 2 lanes
  (L004, L005). Read structure: R1 = 28 bp (16 bp cell barcode + 12 bp UMI),
  R2 = 90 bp (cDNA).
- **FASTQ**: `A4853_SP290_034_S17_L00{4,5}_R{1,2}_001.fastq.gz`, one shared
  set of 4 files for all 14 multiplexed samples.

## 2. Cell Ranger multi (demultiplexing + alignment + counting)

- **Version**: Cell Ranger multi **8.0.1**.
- **Reference**: `refdata-gex-mm10-2020-A` (mouse, mm10).
- **Probe set**: `Chromium_Mouse_Transcriptome_Probe_Set_v1.0.1_mm10-2020-A.csv`.
- **Config** (`config.csv`, abbreviated to the samples used in this
  manuscript — the full config processed all 14 multiplexed samples in one
  run):

  ```ini
  [gene-expression]
  reference,/.../cellranger/indices/gex/refdata-gex-mm10-2020-A
  probe-set,/.../cellranger-8.0.1/probe_sets/Chromium_Mouse_Transcriptome_Probe_Set_v1.0.1_mm10-2020-A.csv
  create-bam,true

  [libraries]
  fastq_id,fastqs,feature_types
  A4853_SP290_034,<path-to-fastq-dir>,Gene Expression

  [samples]
  sample_id,probe_barcode_ids,description
  d69_Colon_Cd45_neg_Syn_1,BC001,d69_Colon_Cd45_neg_Syn_1
  d69_Colon_Cd45_neg_Allo_2,BC002,d69_Colon_Cd45_neg_Allo_2
  ```

- **Output used downstream**: per-sample `sample_raw_feature_bc_matrix.h5`
  (unfiltered probe-barcode matrix — input to CellBender below). Cell Ranger's
  own `sample_filtered_feature_bc_matrix.h5` was not used for the manuscript's
  analysis; CellBender's ambient-RNA-corrected matrix was used instead.

## 3. CellBender (ambient RNA removal)

- **Version**: CellBender 0.3.0 (`remove-background`), run with GPU
  acceleration.
- **Command** (per sample, from the run log):

  ```
  cellbender remove-background \
    --input  <cellranger_sample_dir>/sample_raw_feature_bc_matrix.h5 \
    --output <sample>.h5 \
    --cuda
  ```

- Default priors/thresholds were used (no manual `--expected-cells` /
  `--total-droplets-included` override); CellBender auto-estimated ~3060
  expected cells / ~29 UMI empty-droplet prior for `d69_Colon_Cd45_neg_Syn_1`
  (values differ slightly per sample).
- **Output deposited in GEO**: `<sample>_filtered_seurat.h5` — the
  CellBender-filtered, ambient-RNA-corrected matrix in a format readable
  directly by `Seurat::Read10X_h5()`. This is the file loaded by
  `analysis/01_qc_and_integration.Rmd`.

## Sample ↔ probe barcode mapping (this manuscript's 2 samples)

| Sample | Probe barcode | Group |
|---|---|---|
| `d69_Colon_Cd45_neg_Syn_1` | BC001 | syngeneic (control) |
| `d69_Colon_Cd45_neg_Allo_2` | BC002 | allogeneic (cGVHD) |

(The other 12 probe barcodes in the same physical library correspond to
lung/skin/CD45-positive-colon samples and a day-116 colon timepoint that are
not part of this manuscript or its GEO record.)
