# SET-DSP Phase 4 References

Last reviewed: **2026-08-14**

## Collaboration

- [SET-DSP Google Drive folder](https://drive.google.com/drive/folders/1bXdlsuwAvisAMuagDAN3LxC28Mz7p6xp)
- [`#set-dsp-phase-4`](https://thinkdatasci.slack.com/archives/C0AQAHFH6SG)
- [SET DSP Phase 4 Jira](https://thinking-machines.atlassian.net/jira/software/projects/SETP4/summary)

## Phase 4 at a glance

- Scope: UC4 critical highlight classes **E007–E009, E013–E017**, other Phase 4 highlight classes, unified pipeline, and SLA visibility.
- Deployment order: **DB → DE → UC4 → K8s → UAT verification**.
- set-dsp-uc4/set-dsp-de DEV environment branch is `develop` and `UAT` environment branch is `develop`
- UAT K8s configuration is on the **`uat`** branch; the plan calls for cache prefixes `uc4` and `uc4/model_cache_strategy_b`.
- Primary Dagster job: `financial_statement_pipeline_extraction_job`.

## SET GitHub repositories

Unique repositories are deduplicated by verified Git remote URL.

### Phase 4 core

- [`set-dsp-db`](https://github.com/thinkingmachines/set-dsp-db) — schema and migrations; Phase 4 `critical_pipeline_doc_timings`.
- [`set-dsp-de`](https://github.com/thinkingmachines/set-dsp-de) — document ingestion and `ingestion_run_id` metadata.
- [`set-dsp-uc4`](https://github.com/thinkingmachines/set-dsp-uc4) — UC4 unified financial-statement pipeline, critical highlights, and SLA/performance work.
- [`set-dsp-k8s`](https://github.com/thinkingmachines/set-dsp-k8s) — Dagster/EKS Helm values, Flux branches, and environment configuration.

### Supporting / adjacent

- [`set-dsp-docs`](https://github.com/thinkingmachines/set-dsp-docs) — cross-repository documentation and workspace tooling.
- [`set-dsp-iac`](https://github.com/thinkingmachines/set-dsp-iac) — AWS infrastructure (EKS, RDS, S3, ECR).
- [`set-dsp-iac-azure`](https://github.com/thinkingmachines/set-dsp-iac-azure) — Azure OpenAI, APIM, and Document Intelligence infrastructure.
- [`set-dsp-mle`](https://github.com/thinkingmachines/set-dsp-mle) — ML Engineering / UC1 processing context.
- [`set-dsp-output-api`](https://github.com/thinkingmachines/set-dsp-output-api) — shared Output API for extracted results.

### Legacy / earlier use-case context

- [`set-dsp-phase2-uc2`](https://github.com/thinkingmachines/set-dsp-phase2-uc2) — Phase 2 UC2 agent-based extraction.
- [`set-dsp-phase2-uc3`](https://github.com/thinkingmachines/set-dsp-phase2-uc3) — Phase 2 UC3 evaluation and scoring.
- [`set-dsp-uc2`](https://github.com/thinkingmachines/set-dsp-uc2) — UC2 company ID mapping and entity extraction.
- [`set-dsp-uc3`](https://github.com/thinkingmachines/set-dsp-uc3) — UC3 XM/OCR and translation processing.


## Repository operational references

- [`set-dsp-k8s/README.md`](./set-dsp-k8s/README.md) — EKS, Flux, Helm, and environment operations.
- [`set-dsp-docs/docs/architecture.md`](./set-dsp-docs/docs/architecture.md) — repository map and system architecture.
- [`set-dsp-docs/docs/system-configurations.md`](./set-dsp-docs/docs/system-configurations.md) — shared service and environment configuration.
- [`set-dsp-docs/docs/mops/monitoring_troubleshoots/extraction_monitoring.md`](./set-dsp-docs/docs/mops/monitoring_troubleshoots/extraction_monitoring.md) — extraction monitoring and troubleshooting.
- [`set-dsp-de/docs/uc4-ingestion.md`](./set-dsp-de/docs/uc4-ingestion.md) — UC4 ingestion reference.
- [`set-dsp-db/docs/README.md`](./set-dsp-db/docs/README.md) — RDS access and migration reference.
- [`set-dsp-uc4/Readme.md`](./set-dsp-uc4/Readme.md) — UC4 repository entry point.

## Contacts

- **Hans** — `@tm-hans-dc`; Phase 4 ML Engineer; Developed the Critical Highlight Pipeline; Optimized the pipeline to pass 7-minute SLA.
- **Julia** — `@tm-julia-sabado`; AR/AN evaluation and label work.
- **Klao** — `@tm-klao-srisukwat`; critical-highlight extraction/model context and Phase 4 highlight classes.
- **Alwin** — `@tm-alwin-santos`; critical-highlight extraction/model context and Phase 4 highlight lcasses.
- **Cake** — SET DSP Phase 4 Project Manger; Coordinates delivery internally and externally to SET (client).
- **Best** — `@tm-best-chokulket`; SET DSP Tech lead. Makes architectural and critical decisions.
- **Chiang** - SET DSP Phasee 4 Dashboard Enhancement Web developer
