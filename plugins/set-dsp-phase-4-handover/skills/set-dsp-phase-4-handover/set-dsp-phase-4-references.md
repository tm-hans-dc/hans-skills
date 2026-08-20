# SET-DSP Phase 4 References

Last reviewed: **2026-08-20**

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
- [`set-dsp-iac-azure](https://github.com/thinkingmachines/set-dsp-iac-azure) - infrastructure code for setting up cloud resources in Azure.

### Supporting / adjacent

- [`set-dsp-docs`](https://github.com/thinkingmachines/set-dsp-docs) — cross-repository documentation and workspace tooling.
- [`set-dsp-iac`](https://github.com/thinkingmachines/set-dsp-iac) — AWS infrastructure (EKS, RDS, S3, ECR).
- [`set-dsp-iac-azure`](https://github.com/thinkingmachines/set-dsp-iac-azure) — Azure OpenAI, APIM, Document Intelligence, private networking, and Terraform deployment automation. Read its [`terraform/README.md`](https://github.com/thinkingmachines/set-dsp-iac-azure/blob/develop/terraform/README.md) before making an infrastructure change.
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
- [`set-dsp-iac-azure/terraform/README.md`](https://github.com/thinkingmachines/set-dsp-iac-azure/blob/develop/terraform/README.md) — Azure Terraform prerequisites, environment setup, state backend, planning, and apply workflow.
- [`set-dsp-iac-azure/buildspec.yaml`](https://github.com/thinkingmachines/set-dsp-iac-azure/blob/develop/buildspec.yaml) — CodeBuild bootstrap and Terraform deployment workflow. It retrieves environment configuration from AWS Systems Manager Parameter Store.

## Azure IaC handover notes

- The Azure IaC repository has two Terraform roots: `terraform/staging` provisions the DEV environment, while `terraform/production` provisions production. Check the selected `TF_ENV` and pipeline before any operation.
- There is no separate Azure UAT Terraform root. Confirm which Azure endpoint the UC4 environment under test uses; UAT verification may use an endpoint shared with the development setup.
- GPT-5.4 is defined in `terraform/modules/gptstack/openai.tf`. The deployment name is `gpt-5.4`, the model version is `2026-03-05`, and capacity is selected by environment. Both regional Azure OpenAI accounts must be healthy after deployment.
- The APIM subscription resource is in `terraform/modules/gptstack/api_management.tf`. Its subscription identifier is supplied as the `apim_subscription_id` Terraform variable. The environment-specific AWS Systems Manager `terraform_tfvars` parameter must include that variable before CodeBuild runs.
- A previous deployment replaced the APIM subscription because Azure returned two equivalent API identifiers: `openai-api` and `openai-api;rev=1`. The replacement regenerated the APIM key. The current Terraform lifecycle protection preserves the subscription and ignores this representation-only `api_id` difference. A plan showing `openai_sub` replacement must be treated as a deployment blocker.
- Normal validation is: review the Terraform plan, confirm there is no APIM subscription replacement, apply through the approved CodeBuild pipeline, run regional Azure OpenAI checks, and then test the managed APIM endpoint. Keep API keys and secret values only in the approved secret-management systems.
- The CodeBuild bootstrap previously failed when the Azure CLI installer encountered an unavailable third-party APT repository. The repository now isolates that repository failure before installing Azure CLI; if the install step fails again, inspect the CodeBuild image and package sources before changing Terraform.

## Contacts

- **Hans** — `@tm-hans-dc`; Phase 4 ML Engineer; Developed the Critical Highlight Pipeline; Optimized the pipeline to pass 7-minute SLA.
- **Julia** — `@tm-julia-sabado`; AR/AN evaluation and label work.
- **Klao** — `@tm-klao-srisukwat`; critical-highlight extraction/model context and Phase 4 highlight classes.
- **Alwin** — `@tm-alwin-santos`; critical-highlight extraction/model context and Phase 4 highlight lcasses.
- **Cake** — SET DSP Phase 4 Project Manger; Coordinates delivery internally and externally to SET (client).
- **Best** — `@tm-best-chokulket`; SET DSP Tech lead. Makes architectural and critical decisions.
- **Chiang** - SET DSP Phasee 4 Dashboard Enhancement Web developer
