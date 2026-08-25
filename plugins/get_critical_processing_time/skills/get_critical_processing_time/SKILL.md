---
name: get_critical_processing_time
description: Get read-only per-file processing times for the SET DSP critical financial-statement pipeline after confirming the DEV or UAT environment and required Dagit port-forward.
---

# Critical processing time

Use this skill when a user needs per-file processing time, critical-fin SLA timing, or a timing report for `financial_statement_pipeline_extraction_job`. The default workflow is the canonical timing report in the `sla-uc4` checkout. It reads persisted `critical_pipeline_doc_timings` records and writes a detail report plus client and statistics views; it does not change database rows, Dagster runs, sensors, S3 objects, or source manifests.

Use the DE sensor tick as the default measurement boundary. The canonical report prefers `de_tick_utc` when it is present. When an explicit tick-source choice is needed, `sla_report.py` supports `--tick-source de` (the default and the client-facing DE-to-ready measurement) and `--tick-source uc4` (a valid secondary diagnostic from the UC4 auditor-note sensor tick to ready). Do not present the UC4-tick result as the DE-to-ready SLA.

## Mandatory environment and Dagit prerequisite

At the start of every use of this skill, ask the user: **“Which environment should I use: DEV or UAT?”** Do not infer the environment from a database name, branch, date, manifest, or available port. Do not run either report until the user has explicitly selected `DEV` or `UAT`.

Dagit port-forwarding is mandatory for this skill, even when a particular successful timing row could technically be read without a Dagit lookup. Keep the port-forward terminal open and use the matching URL:

| Environment | Dagit URL | Port-forward command from `set-dsp-docs` |
| --- | --- | --- |
| DEV | `http://127.0.0.1:8088` | `source .envrc && make dagit_ssm` |
| UAT | `http://127.0.0.1:8089` | `source .envrc && make dagit_ssm_uat` |

Verify that the selected URL is reachable before running a report. If the environment is unspecified, the port-forward is not active, or the URL does not match the selected environment, stop and ask the user to resolve it. Never silently switch ports or use `--skip-dagit`.

## Required workflow

1. Establish the evidence scope.

   - Confirm the target environment and deployed DE/UC4 revisions when the result is being used as environment evidence.
   - Require an inclusive `AFTER` date and exclusive `BEFORE` date in `YYYY-MM-DD` form. The report filters on `db_ready_utc`, not on the DE sensor date, so a late-ready file can fall outside an ingestion-day window.
   - Use either a local run-set manifest or an `s3://.../` prefix when the user supplied a cohort. Do not combine them. A local manifest must be a CSV with a required `filename` column and an optional `news_group_id` column. Every `filename` must be non-blank; use the ZIP basename with or without the `.zip` suffix and with or without a leading `YYYY-MM-DD_` prefix. `news_group_id` is an additional matching key, not a replacement for `filename`.
   - Preserve source manifests. Write new evidence artifacts under an output directory or `/tmp`; never overwrite the source list.

   Minimum manifest format:

   ```csv
   filename,news_group_id
   2026-08-10_0216FIN260620261057088610T.zip,132003505
   2026-08-10_0880FIN230120251719340912T.zip,
   ```

2. Prepare read-only database access.

   ```bash
   # In a separate terminal, select exactly one command after the user answers.
   cd /Users/hansdecastro/tm/set/phase4/repos/set-dsp-docs
   source .envrc
   make dagit_ssm       # DEV → http://127.0.0.1:8088
   # For UAT, use `make dagit_ssm_uat` instead.

   # Then establish the RDS tunnel used by the selected environment.
   cd /Users/hansdecastro/tm/set/phase4/repos/sla-uc4
   source .envrc
   make rds
   ```

   Use the configured RDS tunnel or `PIPELINE_BENCHMARK_RDS_DSN`. Do not print credentials or commit generated reports. Dagit remains a required active prerequisite for both report paths.

3. Run the canonical report.

   ```bash
   poetry run python pipeline-benchmarking/critical_pipeline_timings_report.py \
     --after YYYY-MM-DD \
     --before YYYY-MM-DD \
     --dagit-url http://127.0.0.1:8088 \
     --manifest /absolute/path/to/run-manifest.csv \
     --output /tmp/critical-processing-time-detail.csv \
     --client-output /tmp/critical-processing-time-client.csv \
     --stats-output /tmp/critical-processing-time-stats.csv
   ```

   Replace the example `--dagit-url` with `http://127.0.0.1:8089` for UAT. Use `--s3-prefix s3://bucket/prefix/` instead of `--manifest` when the cohort is defined by S3. Keep the report's normal ready-end resolution enabled. If a selected row is non-success or missing a measured ready status, use the already-enabled matching Dagit endpoint; do not silently promote an estimated critical-end timestamp to a successful DB-ready measurement.

   The `--client-output` CSV is the per-file processing-time view. The `--stats-output` CSV is the whole-batch summary and contains the minimum, maximum, mean, and p95 for each reported metric.

   When an explicit tick source or DE-to-UC4 handoff join is required, `sla_report.py` is also supported:

   ```bash
   poetry run python pipeline-benchmarking/sla_report.py \
     --tick-source de \
     --join-mode tag \
     --after YYYY-MM-DD \
     --before YYYY-MM-DD \
     --dagit-url http://127.0.0.1:8088 \
     --manifest /absolute/path/to/run-manifest.csv \
     --output /tmp/critical-processing-time-sla-report.csv
   ```

   Replace the example `--dagit-url` with `http://127.0.0.1:8089` for UAT. Do not pass `--skip-dagit`. `--tick-source de` is the explicit default for the client-facing measurement. Use `--tick-source uc4` for the secondary UC4-tick diagnostic; it is supported by the script and measures from the UC4 auditor-note sensor tick. In DE mode, prefer `--join-mode tag`, which links through `set_dsp/ingestion_run_id`; use `basename` only for an explicitly documented interim join.

4. Match and interpret rows.

   - Match a manifest row by the exact normalized `zip_filename` stem first. The report also retains a row when `document_news_group_id` matches; call out any news-group-only or filename-mismatch match instead of treating it as an exact file match.
   - Treat duplicate ZIPs, duplicate run IDs, and multiple news-group matches as ambiguous. Keep each identity visible rather than collapsing reruns into one logical document.
   - Preserve `critical_pipeline_run_id`, `ingestion_run_id`, `zip_filename`, `document_news_group_id`, `flow_name`, `db_ready_status`, `measurement_version`, and the lifecycle timestamps in the detail evidence.
   - Verify that `flow_name` is `critical_fin` before presenting a row as a critical financial-statement result. This is an operator validation guard; the report does not filter by flow name.

5. Report the correct metric.

   - Treat `total_sla_ms` / `total_run_sla` as a DB-ready SLA outcome only when the row has an exact successful ready status. The report may calculate fallback-derived durations for `dagster_critical_end` and `dagster_critical_end_estimated`; present those as diagnostic processing durations, not successful DB-ready SLA outcomes. The intended boundary is resolved tick → resolved database-ready/end timestamp; the report prefers the DE sensor tick and otherwise records a UC4 critical-pipeline tick.
   - Keep `critical_pipeline_total_ms` separate: UC4 sensor tick → database ready.
   - Keep `ingestion_total_ms` separate: DE sensor tick → DE ingestion end. `ingestion_processing_ms` is the DE start → DE ingestion end component.
   - Keep `prep_document_ms` and `ml_processing_ms` as breakdowns. `ml_processing_ms` is critical extraction time, not total processing time.
   - Treat `success` as persisted DB-ready data with no Dagit lookup. Treat `dagster_critical_end` and `dagster_critical_end_estimated` as computed fallback durations, not successful DB-ready measurements. If no usable end timestamp exists, label the row unmeasured rather than calculating from a surrogate.

6. Validate the result before handing it off.

   - Compare the selected row count with the manifest or S3 cohort and classify missing, extra, duplicate, and unmeasured rows. The report filters on `db_ready_utc`, so rows with a null ready timestamp are excluded before fallback enrichment; a complete-looking report is not proof that every cohort row was measured.
   - Check that accepted rows have non-empty ZIP identity, unique critical run IDs, the expected `critical_fin` flow, and non-negative durations.
   - Check UTC ordering when timestamps are present: DE tick ≤ DE launch ≤ DE start ≤ DE end, and UC4 tick ≤ run start ≤ critical extraction start ≤ ready/end.
   - Confirm that successful `total_sla_ms` agrees with the resolved tick-to-end timestamp within report rounding, and do not substitute Output API latency or an old Dagster harvest for the canonical value. Fallback durations may appear in the report’s derived statistics and seven-minute classification, but must be labeled diagnostic-only rather than a DB-ready SLA pass/fail.
   - Require a real DE or UC4 tick. The report can internally fall back to `db_ready_utc` when both ticks are absent, which can look like a zero-duration result; classify such a row as invalid/unmeasured for SLA interpretation.
   - Keep the detail CSV as the audit record; Dagit enrichment updates `db_ready_utc` and status in the in-memory row used for client/statistics views, but does not recompute the original detail-row `total_sla_ms`.

## Important boundaries

- This is a read-only measurement workflow. Resetting sensors, changing cursors or run keys, rerunning pipelines, editing S3, updating timing rows, and changing manifests are outside the skill.
- The report's time window is based on `db_ready_utc`; state that explicitly in the result.
- A missing timing row is not proof that extraction failed because observability writes can soft-fail. Inspect the corresponding UC4 run and document state separately when coverage is missing, especially when `db_ready_utc` is null and therefore outside the report window.
- Use the upstream tag-linked SLA report only to investigate DE-to-UC4 handoff or join misses. Use the canonical timing report for final per-file values.
- Batch-run processing-time summaries are shared in the [\[INT\] SET Phase 4 - End-To-End Testing, Batch runs summary sheet](https://docs.google.com/spreadsheets/d/1h84ueGNBmpGi4e2JDR2nA7jec7z52syGk0vBXFsv4pU/edit?gid=685395193#gid=685395193). Use it as shared batch-run context or a cross-check; keep the canonical per-file report as the evidence source.

For command details, metric boundaries, and fallback status handling, read [processing-time-procedure.md](references/processing-time-procedure.md).
