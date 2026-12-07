# MSR2027 — SpecMine

Replication package for **"The Anatomy of a Specification: Exploring Structure and Evolution in Spec-Driven Development"** (MSR 2027 Mining Challenge).

## Research Questions

- **RQ1:** Are a specification's initial structural elements and unresolved markers associated with the likelihood of being revised at least once within its first 30 days?
- **RQ2:** How do specification characteristics differ across SDD tools?

## Contents

| Path | Description |
|------|-------------|
| `specmine_analysis.ipynb` | Main analysis notebook (RQ1 + RQ2) |
| `specmine_out/` | Cleaned data, validation files, and results (see below) |

### `specmine_out/`

| File | Description |
|------|-------------|
| `rq1_clean.csv` / `rq1_clean.parquet` | RQ1 cleaned dataset (3,105 specs) |
| `rq2_clean.csv` / `rq2_clean.parquet` | RQ2 cleaned dataset |
| `rq1_attrition.csv`, `rq2_attrition.csv` | Sample attrition |
| `rq1_feature_drift.csv`, `rq1_parser_validation.csv` | Validation / drift checks |
| `first_versions.jsonl` | Initial version of each specification |
| `rq1_results/` | RQ1 result tables (CSV) and figures (PNG, PDF) |

## Large Files Not in This Repository

GitHub rejects files over 100 MB, so the largest data file from the original Google Drive folder (`LOG6307E_SpecMine`) is not included here:

- `specmine_out/specs.jsonl.gz` (998 MB)

### Recreating `specs.jsonl.gz`

Run the download cell in `specmine_analysis.ipynb` (**Part 1**, the cell beginning `# Download in parallel`). It will:

1. Download the file directly from the SpecMine archive on Zenodo (record `22102780`)
2. Reassemble it in `specmine_out/`
3. Verify its size and CRC32

No other step is needed to recreate it.

> **Note:** All other files are reproduced exactly as in the source Drive folder.
