# Processing-time procedure reference

This reference supports `get_critical_processing_time`. It records the read-only procedure for producing per-file critical financial-statement timing evidence.

## Default command

First confirm whether the target is DEV or UAT, then keep the matching Dagit port-forward active for the entire report run:

```bash
# DEV
cd /Users/hansdecastro/tm/set/phase4/repos/set-dsp-docs
source .envrc
make dagit_ssm
# Use http://127.0.0.1:8088

# UAT instead:
# make dagit_ssm_uat
# Use http://127.0.0.1:8089
```

From the `sla-uc4` checkout, source the selected environment and establish the approved RDS tunnel before running:

```bash
poetry run python pipeline-benchmarking/critical_pipeline_timings_report.py \
  --after 2026-08-10 \
  --before 2026-08-11 \
  --dagit-url http://127.0.0.1:8088 \
  --manifest /absolute/path/to/run-manifest.csv \
  --output /tmp/critical-pipeline-doc-timings-2026-08-10.csv \
  --client-output /tmp/critical-pipeline-client-2026-08-10.csv \
  --stats-output /tmp/critical-pipeline-stats-2026-08-10.csv
```

The date range is `[after, before)`, interpreted against `db_ready_utc`. Replace `--manifest` with `--s3-prefix s3://bucket/prefix/` for an S3-defined run set; the two filters are mutually exclusive.

Use the generated outputs as follows: `--client-output` contains one per-file processing-time row, while `--stats-output` contains whole-batch minimum, maximum, mean, and p95 values for each metric.

The default boundary is the DE sensor tick. When explicit source selection is required, use the existing SLA report:

```bash
# Client-facing DE sensor tick → ready measurement.
poetry run python pipeline-benchmarking/sla_report.py \
  --tick-source de \
  --join-mode tag \
  --after 2026-08-10 \
  --before 2026-08-11 \
  --dagit-url http://127.0.0.1:8088 \
  --manifest /absolute/path/to/run-manifest.csv \
  --output /tmp/critical-processing-time-sla-2026-08-10.csv

# Secondary UC4 auditor-note sensor tick → ready diagnostic.
poetry run python pipeline-benchmarking/sla_report.py \
  --tick-source uc4 \
  --after 2026-08-10 \
  --before 2026-08-11 \
  --dagit-url http://127.0.0.1:8088 \
  --manifest /absolute/path/to/run-manifest.csv \
  --output /tmp/critical-processing-time-uc4-2026-08-10.csv
```

The script defines `--tick-source` choices `de` and `uc4`, with `de` as its default. In DE mode, `--join-mode tag` is the preferred correlation because it uses `set_dsp/ingestion_run_id`; `basename` is an interim compatibility mode. The UC4 option is valid, but it is a secondary diagnostic and must not be reported as the DE-to-ready SLA.

Always use `http://127.0.0.1:8088` for DEV or `http://127.0.0.1:8089` for UAT, and pass that URL explicitly with `--dagit-url`. Do not use `--skip-dagit` for this skill.

## End-time resolution

Dagit port-forwarding is a mandatory prerequisite. The report keeps rows with exact `db_ready_status = success` unchanged and does not query Dagit for them, but the skill still requires the selected Dagit endpoint to be active. For selected rows whose ready status is not successful or is missing, it attempts to enrich the end timestamp from that endpoint. `dagster_critical_end` and `dagster_critical_end_estimated` can produce computed durations, but they are not successful DB-ready measurements. If no usable Dagit end is available, retain the original status and leave the processing duration unmeasured.

Dagit enrichment changes `db_ready_utc` and status in the in-memory row used for client/statistics derivation. The original detail-row `total_sla_ms` value is not recomputed before the detail CSV is written, so interpret the detail timestamp/status together and use the derived views for fallback-resolved durations. Keep the status and `measurement_version` with every value.

Require a real DE or UC4 tick before interpreting a duration. The report can internally use `db_ready_utc` when both tick fields are absent; treat that potential zero-duration result as invalid/unmeasured rather than as a valid SLA measurement.

## Identity and output checks

The detail report is the audit source. Join a requested file by normalized ZIP stem first; the report also retains rows whose `document_news_group_id` matches, even when a filename is present but differs. Call out news-group-only and filename-mismatch matches. Preserve both `critical_pipeline_run_id` and `ingestion_run_id`; duplicate identities must be called out rather than deduplicated by document.

The client view is derived from the detail rows and includes fields such as `filename`, `ingestion_total_time`, `critical_pipeline_total_time`, `ingestion_processing_time`, `ml_processing_time`, `total_processing_time`, and the seven-minute classification. The stats view contains metrics such as `total_run_sla`. Ready status and tick source remain important interpretation fields in the detail/derived reporting path; do not assume they are client CSV columns. Neither derived view replaces the detail evidence.

For a defensible handoff, record:

- environment and deployed revision, if relevant;
- UTC window and cohort source;
- selected, matched, missing, duplicate, and unmeasured counts;
- ready-status distribution and any Dagit-resolved rows;
- metric boundary used for “processing time”; and
- output paths for the detail, client, and stats CSVs.

Remember that the report window is applied to `db_ready_utc` before enrichment. Rows with a null ready timestamp are not returned by the default query, so use the upstream run/document evidence to classify cohort rows that never became reportable.

Batch-run processing-time summaries are shared in the [\[INT\] SET Phase 4 - End-To-End Testing, Batch runs summary sheet](https://docs.google.com/spreadsheets/d/1h84ueGNBmpGi4e2JDR2nA7jec7z52syGk0vBXFsv4pU/edit?gid=685395193#gid=685395193). Treat that sheet as shared batch-run context, not a replacement for the per-file detail evidence.

Never mutate a sensor, Dagster run, database row, S3 object, or source manifest as part of this procedure.
