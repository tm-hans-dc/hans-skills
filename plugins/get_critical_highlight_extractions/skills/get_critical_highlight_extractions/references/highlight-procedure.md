# Critical highlight report procedure

## Input behavior

`pipeline-benchmarking/sensor_highlight_report.py` requires exactly one of `--manifest` and `--s3-prefix`, plus `--sensor-date`.

For `--manifest`, `load_manifest_zip_names` supports either:

- plain text, one filename or bare stem per nonblank line; or
- a CSV whose header contains exactly `filename` or `s3_key`.

When a recognized lookup column exists, all other columns are ignored by the script. This makes `filename,Symbol,Year,Quarter` a suitable source manifest for an enriched report, but `Symbol,Year,Quarter` without `filename` or `s3_key` is not. A full S3 key is reduced to its basename; a bare stem receives a `.zip` suffix.

For `--s3-prefix`, the helper lists case-insensitive `.zip` objects under the prefix in listing order. The resulting report has no Symbol/Year/Quarter values unless a separate source list is joined afterward.

## Raw output

The native CSV columns are:

```text
zip_file_name,dagster_run_id,status,extracted_highlight_codes,extracted_highlight_classes
```

`zip_file_name` is the normalized manifest filename. The sensor lookup first tries `financial_statements/{sensor_date}/{stem}.zip`; for a bare stem it also tries `{stem}_with_T.zip`, preferring the canonical filename if both runs exist. `dagster_run_id` and `status` come from Dagit. A missing run is represented by an empty run ID and `NOT_FOUND`.

`extracted_highlight_codes` contains distinct, non-empty `document` extraction codes ordered by run ID and code. The SQL includes both of these source pairs:

```text
critical_fin / critical_highlights
fin / auditor_reports_highlights
```

`extracted_highlight_classes` maps the raw codes, in the same order, using the `class_en` column in `src/extractor/auditor/classes/config/class_mapping.csv`. If a code is absent from that mapping, retain `<unmapped:CODE>` and keep the raw-code column.

## Enriching Symbol/Year/Quarter

When the final deliverable must identify SET files by Symbol, Year, and Quarter:

1. Preserve the source CSV and its row order before invoking the report.
2. Normalize the source lookup value exactly as the report does: take the basename and add `.zip` when absent.
3. Join the raw report’s `zip_file_name` to that normalized value.
4. Emit `Symbol`, `Year`, and `Quarter` before the native report columns. Keep source values unchanged and retain every source row, including `NOT_FOUND` rows.
5. Check for duplicate normalized filenames before joining. Do not silently choose one source row or one run when the source contains duplicates.

The three identifier columns are therefore required for the enriched dataset output, not for the report script’s own lookup. Keep both raw and enriched outputs so the transformation is auditable.

## Example commands

DEV:

```bash
cd /Users/hansdecastro/tm/set/phase4/repos/sla-uc4
poetry run python pipeline-benchmarking/sensor_highlight_report.py \
  --manifest /absolute/path/to/highlight-manifest.csv \
  --sensor-date 2026-08-26 \
  --dagit-url http://127.0.0.1:8088 \
  --output /tmp/sensor-highlight-report-raw.csv
```

UAT uses the same command with `--dagit-url http://127.0.0.1:8089` and the UAT Dagit port-forward. An S3-defined cohort uses `--s3-prefix` in place of `--manifest`.
