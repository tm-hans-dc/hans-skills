---
name: verify-de-ingestion
description: Investigate whether files from a Symbol/Year/Quarter list were ingested by DE into an S3 financial_statements sensor-date prefix, including renamed files, corrected symbols, pending replacements, ordered merged reports, and optional backups.
---

# DE ingestion verification

Use this skill when a user needs to verify files produced by the DE ingestion flow, especially when the S3 filename may differ from the filename in a source list. The implementation is `sla-uc4/pipeline-benchmarking/verify_de_ingestion.py`. This script is from https://github.com/thinkingmachines/set-dsp-uc4/blob/feature/sla-report-benchmarking/pipeline-benchmarking/verify_de_ingestion.py . the `sla-uc4` folder is just because the repo/branch is cloned with that name.

The primary match key is `(Symbol, Year, Quarter)` from S3 object metadata. Do not rely on filenames or `news_group_id` when comparing separate SET snapshots. The verifier reads metadata written by DE, including `securitysymbol`, `year`, `quarter`, `scpnewsgroup`, `scpnewsgroupid`, and `ingestion_run_id`.

## Required workflow

1. Establish provenance and scope.

   - Identify the source CSV or exported Google Sheet, the exact S3 bucket, the exact `financial_statements/{sensor_date}/` prefix, and whether the request is for Thai files only.
   - Always pass `--bucket` explicitly. The script default is the staging bucket and must not be assumed to be correct for UAT.
   - The default behavior is Thai-only, matching the UC4 Thai sensor naming rule. Use `--include-non-thai` only when the investigation explicitly includes non-Thai files.
   - Preserve the source CSV unchanged. Create derived manifests and reports in a separate output directory.

2. Build a metadata-match manifest for the eligible rows.

   - Use columns exactly `Symbol,Year,Quarter`.
   - Do not populate a `filename` column when the objective is to discover the actual S3 filename. In the script, a populated `filename` causes metadata-match mode to pass that value through instead of searching S3 for the row.
   - Exclude rows explicitly marked as not yet uploaded, such as `SET Note = อัพโหลดเพิ่ม on 1 Sep`. Keep those rows in the final merged report, but mark them `not_checked_pending_upload` and leave verification fields blank.
   - Keep a stable source row identifier (`No.` or original row number) when later merging results. This is required when the same Symbol appears more than once.

3. Run metadata matching.

   ```bash
   poetry run python pipeline-benchmarking/verify_de_ingestion.py \
     --sensor-date YYYY-MM-DD \
     --bucket BUCKET_NAME \
     --metadata-match-csv PATH/to/metadata-manifest.csv \
     --metadata-match-output PATH/to/raw-verification.csv
   ```

   This mode scans the S3 date prefix, reads object metadata, and writes one output row per input key. The `filename` field in the raw output is a basename, not a full S3 URI. It also reports `ingestion_run_id`, `scpnewsgroup`, and `scpnewsgroupid`.

4. Handle corrected symbols only when supported by source evidence.

   - If a first pass reports a row missing and that row has a non-empty `Remark` containing the corrected symbol, create a second manifest that replaces `Symbol` with `Remark` for that specific missing row.
   - Do not replace every symbol in `Remark`; remarks may be unrelated notes, aliases, or replacement explanations.
   - Keep the original Symbol and Remark in the merged report. Add a separate `Verified symbol` column to show the key actually used for the successful match.
   - Rerun the same metadata-match command with a new manifest and output filename. Preserve both passes for auditability.

5. Produce the ordered merged report.

   - Start from the original source CSV and preserve its exact row order and original columns.
   - Join verification results by the corrected `(Symbol, Year, Quarter)` key plus the stable source row identity. Do not reorder by S3 filename or by the verifier output.
   - Append at least these columns: `Verification status`, `Verified symbol`, `Verified S3 key`, `ingestion_run_id`, `scpnewsgroup`, and `scpnewsgroupid`.
   - Convert the raw basename to the full key:

     `s3://BUCKET_NAME/financial_statements/YYYY-MM-DD/{filename}`

   - Use `matched` when a key was found, `missing` when an eligible key was not found, and `not_checked_pending_upload` for intentionally excluded future-upload rows.
   - Report counts for eligible rows, matched rows, missing rows, ambiguous/multiple matches, and pending rows. Keep the raw verifier output alongside the merged report.

6. Optional backup.

   - Backups are a separate, explicitly authorized action; verification itself does not copy, move, or delete S3 objects.
   - Before copying, validate that the merged report has the expected number of `matched` rows, unique non-empty `Verified S3 key` values, and the intended destination prefix.
   - Check the destination prefix first. If it already contains objects, stop and ask whether overwrite or a new prefix is intended.
   - Copy objects within S3; do not delete or move the originals. Verify the destination object count after the copy.

## Dataset-specific provenance and replacement context

The original non-dev dataset CSV used in the Phase 4 SIT/UAT investigation was exported from this Google Sheet:

https://docs.google.com/spreadsheets/d/1LUIv3f5QTb_Yg4nwaHZGqZBmJTjJKrTm24flMfA_dRE/edit?gid=718933744#gid=718933744

At the end of SIT, SET informed the team through PM Cake that five files in the 24-file dataset would be replaced. The replacement files were not yet uploaded at the time of the UAT verification. In the working CSV, rows marked `SET Note = อัพโหลดเพิ่ม on 1 Sep` represent future uploads. Treat this as dataset context, not as a universal date rule: confirm the current upload status and requested sensor date before checking those rows.

For this dataset, the first pass used the listed symbols. Six rows were missing and had corrected symbols in `Remark`: `JKN → JMT`, `MAX → MBAX`, `PRIME → PRIN`, `SMK → SMT`, and `TURTLE → TVDH` for both quarters. A corrected second pass matched all 24 uploaded rows.

## Important distinctions

- `--metadata-match-csv` discovers S3 objects by metadata and is the preferred mode when SET/DE may rename files.
- `--benchmark-csv` matches a benchmark list and can emit matched, missing, extras, ambiguous, and metadata-error reports; use it when the benchmark CSV is the intended comparison model.
- `--manifest-csv` verifies an existing run-set manifest by filename/key and is not the right mode for discovering renamed S3 files from Symbol/Year/Quarter.
- `--write-manifest` creates a run-set manifest from matched rows; it is different from `--metadata-match-csv`.
- `--relocate-extras` mutates S3 and must not be used during a read-only investigation.
- Resetting Dagster runs, changing cursors, deleting S3 objects, or editing the DE calendar is outside this skill's verification scope and requires a separate explicit request.

For the detailed command and report-shaping procedure, read [verification-procedure.md](references/verification-procedure.md).
