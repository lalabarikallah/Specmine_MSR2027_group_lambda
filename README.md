MSR2027 — SpecMine
Replication package for “The Anatomy of a Specification: Exploring Structure and Evolution in Spec-Driven Development” (MSR 2027 Mining Challenge).

Contents
specmine_analysis.ipynb — main analysis notebook (RQ1 + RQ2)
specmine_out/
rq1_clean.csv / rq1_clean.parquet — RQ1 cleaned dataset (3,105 specs)
rq2_clean.csv / rq2_clean.parquet — RQ2 cleaned dataset
rq1_attrition.csv, rq2_attrition.csv — sample attrition
rq1_feature_drift.csv, rq1_parser_validation.csv — validation / drift checks
first_versions.jsonl — initial version of each specification
rq1_results/ — RQ1 result tables (CSV) and figures (PNG, PDF)

Large files not in this repository
GitHub rejects files over 100 MB, so the largest data file from the original Google Drive folder (LOG6307E_SpecMine) is not included here:

specmine_out/specs.jsonl.gz (998 MB)

If you need specs.jsonl.gz, run the download cell in specmine_analysis.ipynb (Part 1, the cell beginning # Download in parallel): it downloads the file directly from the SpecMine archive on Zenodo (record 22102780), reassembles it in specmine_out/, and verifies its size and CRC32. No other step is needed to recreate it.

All other files are reproduced exactly as in the source Drive folder.

•  RQ1: Are a specification's initial structural elements and unresolved markers associated with the likelihood of being revised at least once within its first 30 days?
•  RQ2: How do specification characteristics differ across SDD tools? 
