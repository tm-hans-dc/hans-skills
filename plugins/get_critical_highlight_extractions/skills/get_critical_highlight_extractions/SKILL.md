---
name: get_critical_highlight_extractions
description: Get read-only per-file critical-highlight extraction codes and English labels for SET DSP financial-statement sensor runs after confirming the DEV or UAT environment and required Dagit port-forward.
---

# Critical highlight extractions

Use this skill when a user needs the extracted auditor highlight codes or English highlight classes for a cohort of SET DSP financial-statement files. The implementation is `sla-uc4/pipeline-benchmarking/sensor_highlight_report.py`. It matches sensor-launched Dagster runs through Dagit, reads highlight codes from RDS in read-only mode, and writes a CSV. It does not change Dagster runs, sensors, S3 objects, database rows, or the source manifest.

The report extracts distinct non-empty codes from both `critical_fin`/`critical_highlights` and `fin`/`auditor_reports_highlights`. It retains raw codes and maps them to `class_en` labels from `src/extractor/auditor/classes/config/class_mapping.csv`; unknown codes are shown as `<unmapped:CODE>`.

## Mandatory environment and Dagit prerequisite

At the start of every use of this skill, ask the user: **“Which environment should I use: DEV or UAT?”** Do not infer the environment from a database name, branch, date, manifest, or available port. Do not run the report until the user explicitly selects `DEV` or `UAT`.

Dagit port-forwarding is mandatory. Keep the port-forward terminal open and use the matching URL:

| Environment | Dagit URL | Port-forward command from `set-dsp-docs` |
| --- | --- | --- |
| DEV | `http://127.0.0.1:8088` | `source .envrc && make dagit_ssm` |
| UAT | `http://127.0.0.1:8089` | `source .envrc && make dagit_ssm_uat` |

Verify that the selected URL is reachable before running the report. If the environment is unspecified, the port-forward is inactive, or the URL does not match the selected environment, stop and ask the user to resolve it. Always pass the matching `--dagit-url` explicitly.

## Manifest and output rules

The script accepts exactly one input source:

- `--manifest`: a plain text file with one ZIP filename or stem per nonblank line, or a headered CSV containing an exact `filename` or `s3_key` column.
- `--s3-prefix`: a slash-terminated `s3://.../` prefix; the script lists ZIP objects using the configured AWS credentials.

`Symbol`, `Year`, and `Quarter` are not required by the script for lookup. However, when producing the dataset report, require a headered CSV with `filename,Symbol,Year,Quarter` (or `s3_key,Symbol,Year,Quarter`) and preserve it unchanged. The script ignores the extra identifier columns and emits only `zip_file_name`, `dagster_run_id`, `status`, `extracted_highlight_codes`, and `extracted_highlight_classes`. Merge those three identifier columns back into the final output by normalized filename, preserving the source manifest order. Do not pass a Symbol/Year/Quarter-only CSV: without `filename` or `s3_key`, the script treats each whole CSV line as a filename.

Use the ZIP basename or a full S3 key in the lookup column. The script strips directories and adds `.zip` to a bare stem. For a bare stem, sensor lookup tries `<stem>.zip` first and then `<stem>_with_T.zip`; the report displays the canonical normalized filename.

Preferred enriched manifest format:

```csv
filename,Symbol,Year,Quarter
0216FIN260620261057088610T.zip,0216,2026,2
0880FIN230120251719340912T.zip,0880,2025,1
```

The final enriched report should retain, at minimum, these columns in this order: `Symbol`, `Year`, `Quarter`, `zip_file_name`, `dagster_run_id`, `status`, `extracted_highlight_codes`, and `extracted_highlight_classes`. Use a separate output path; never overwrite the source manifest.

## Required workflow

1. Confirm the environment, sensor date, cohort source, and output paths. Use either the enriched local manifest or `--s3-prefix`, never both.
2. Start the matching Dagit port-forward using the selected environment. Establish the configured RDS tunnel from the `sla-uc4` checkout when required by the environment:

   ```bash
   cd /Users/hansdecastro/tm/set/phase4/repos/sla-uc4
   source .envrc
   make rds
   ```

3. Run the raw report from the `sla-uc4` checkout. For DEV:

   ```bash
   poetry run python pipeline-benchmarking/sensor_highlight_report.py \
     --manifest /absolute/path/to/highlight-manifest.csv \
     --sensor-date YYYY-MM-DD \
     --dagit-url http://127.0.0.1:8088 \
     --output /tmp/sensor-highlight-report-raw.csv
   ```

   For UAT, use `http://127.0.0.1:8089` and the UAT port-forward. If the cohort is S3-defined, replace `--manifest` with `--s3-prefix s3://bucket/financial_statements/YYYY-MM-DD/`.

4. Build the final enriched CSV by joining the raw report’s `zip_file_name` to the preserved manifest’s normalized `filename` or S3-key basename. Preserve one row per manifest row and the original order. Keep unmatched rows with `status=NOT_FOUND`; do not silently drop them. If the same normalized filename occurs more than once, retain the duplicate source rows and flag the join as ambiguous rather than collapsing them.
5. Validate that the final row count equals the nonblank manifest row count, that `Symbol`, `Year`, and `Quarter` were carried through without changing source values, and that the highlight code and class lists remain in their report order. Confirm whether each matched Dagit run is `SUCCESS`; a `NOT_FOUND` row means no matching sensor run was found, not that no highlight exists.

For the exact input behavior, SQL scope, output fields, and enrichment procedure, read [highlight-procedure.md](references/highlight-procedure.md).

## Important boundaries

- This is a read-only extraction/reporting workflow. Do not reset sensors, rerun pipelines, change run keys, edit S3, update RDS rows, or mutate the source manifest.
- The report’s output is not a timing report. Use `get_critical_processing_time` for per-file processing duration.
- Do not use `verify-de-ingestion`’s Symbol/Year/Quarter metadata-match manifest directly unless it also contains `filename` or `s3_key`; those columns alone are not valid input for this script.
- Keep the raw five-column report alongside the enriched report for auditability.
