# Verification procedure reference

This reference supports the `verify-de-ingestion` skill. It records the reusable procedure used for the Phase 4 non-dev dataset investigation.

## Input preparation

Assume the source export has columns such as:

`No.,Symbol,Year,Quarter,File name,Highlight Class,Uploaded?,Date Uploaded,Remark,SET Note`

Create a derived metadata manifest with only:

```csv
Symbol,Year,Quarter
AH,2022,1
ANAN,2023,3
```

Leave out rows whose source note explicitly says that the file is a future upload. Do not put the source `File name` into this manifest when the purpose is to discover the actual DE filename.

## First and corrected pass

Run the first pass:

```bash
poetry run python pipeline-benchmarking/verify_de_ingestion.py \
  --sensor-date 2026-08-13 \
  --bucket set-dsp-s3-documents-uat \
  --metadata-match-csv output/non-dev-dataset-for-uat-2026-08-13-metadata-manifest.csv \
  --metadata-match-output output/non-dev-dataset-for-uat-2026-08-13-verification.csv
```

If missing rows have corrected values in `Remark`, make a corrected manifest only for those rows and rerun:

```bash
poetry run python pipeline-benchmarking/verify_de_ingestion.py \
  --sensor-date 2026-08-13 \
  --bucket set-dsp-s3-documents-uat \
  --metadata-match-csv output/non-dev-dataset-for-uat-2026-08-13-corrected-symbol-manifest.csv \
  --metadata-match-output output/non-dev-dataset-for-uat-2026-08-13-corrected-verification.csv
```

The command may return a nonzero exit status when rows are missing. Inspect the report; a missing-row result is an investigation result, not a command failure that should be ignored.

## Report merge rules

Keep both raw verifier outputs. Generate a new CSV from the original source export. For each eligible source row:

1. Determine the lookup symbol: the original Symbol, except for an explicitly evidenced correction from the `Remark` column.
2. Match the verifier output on lookup Symbol, Year, and Quarter.
3. Preserve the original Symbol, Remark, and every original column.
4. Append verification fields in this order:

   `Verification status,Verified symbol,Verified S3 key,ingestion_run_id,scpnewsgroup,scpnewsgroupid`

5. Convert `filename` from the verifier output into a full key using the exact bucket and sensor-date prefix. Do not use a filename from the original sheet when the verifier found a different basename.
6. For intentionally deferred rows, preserve the source row and append `not_checked_pending_upload` with empty verification fields.

For the 2026-08-13 UAT prefix, the full-key pattern was:

```text
s3://set-dsp-s3-documents-uat/financial_statements/2026-08-13/{verified-basename}
```

## Backup validation

If a backup is requested after verification:

1. Count matched rows and unique, non-empty full keys.
2. List the destination prefix read-only.
3. Stop if the destination is non-empty unless overwrite behavior is explicitly approved.
4. Copy each source key to the destination prefix with the same basename.
5. List the destination and confirm the count equals the number copied.

For the completed 24-file SIT/UAT investigation, the destination was:

```text
s3://set-dsp-s3-documents-uat/financial_statements/phase4_24_non_dev_data_set_sit/
```

The backup contained 24 objects and the source objects were left unchanged.
