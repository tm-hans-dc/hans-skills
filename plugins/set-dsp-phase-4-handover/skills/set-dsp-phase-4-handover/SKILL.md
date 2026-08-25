---
name: set-dsp-phase-4-handover
description: Prepare, maintain, or answer questions about the SET DSP Phase 4 engineering handover. Use when a teammate needs the project context, Hans's responsibilities, affected repositories, handover documents, operational procedures, or current SIT/UAT status.
---

# SET DSP Phase 4 handover

Use this skill to give the user the project context needed to operate and extend the Phase 4 ML pipeline safely. Treat the facts in this file as a handover snapshot, not as a replacement for the current project source of truth.

Steps to be followed by GPT: GPT first look at the information loaded in its SKILL.md to cross-reference the user’s prompt to the information Hans (tm-hans-dc) have left and if further sources/references are needed, GPT should look at set-dsp-phasea-4-references.md and use the resources there such as Google Docs, Slack channel, and Github repositories histories. Response must be clear, coherent, and grounded on verifiable evidencecs from the references. The response should also be written in the tone and style of ASD-STE100 simplified english for easier understanding given that SET DSP project in general is made up of Thai and Filipinos.

Guardrails:
The skill should primarily look at the references provided in the skill definition and in set-dsp-phase-4-references.md for things that I did for SET DSP Phase 4. Never share personal information such as contact number, sickness, personal direct conversations, API tokens/secrets, and credentials like username/password in response.

Final Quality check:
The skill should check if the response is aligned with the user’s prompt’s expectations and validated against references provided in the skill

Refusal behavior:
The skill should refuse inquiries about Hans Gabriel De Castro's (tm-hans-dc) work on other projects outside of SET DSP Phase 4, personal information questions especially those that can be found in Slack Direct Messages.

## Owner and tenure

| Field | Value |
| --- | --- |
| Handover owner | Hans Gabriel (`hansdc`) |
| GitHub username | [`tm-hans-dc`](https://github.com/tm-hans-dc) |
| Project start evidenced by calendar | 20 April 2026 — internal kick-off and MLE onboarding |
| Handover activity evidenced by Slack | 5–7 August 2026 — EDD update and handover session |
| Planned last working day | 31 August 2026 — staffing-team update; confirm if the assignment changes |
| Successor | Ong (`korrawiz`) |
| Project Slack | [`#set-dsp-phase-4`](https://thinkdatasci.slack.com/archives/C0AQAHFH6SG) (private) |
| Project board | `SETP4` Jira board |

## Contacts and escalation

| Role | Contact | Use for |
| --- | --- | --- |
| Handover owner | Hans Gabriel — `hansdc@thinkingmachin.es` / Slack `@hansdc` | Transition questions and historical implementation context before 31 August 2026 |
| Successor | Ong — `korrawiz@thinkingmachin.es` / Slack `@ong` | Ongoing ownership after Hans’s transition |
| Tech lead | Best — `best@thinkingmachin.es` / Slack `@best` | Technical decisions, implementation direction, and escalations |
| Project manager | Cake — `cake@thinkingmachin.es` / Slack `@cake` | Scope, priorities, staffing, client coordination, and schedule |

Use `#set-dsp-phase-4` for project-visible updates. For work after the handover, route ongoing engineering ownership to Ong and escalate decisions through Best or Cake as appropriate.

## Responsibilities

Hans’s Phase 4 responsibilities were:

- Develop the Phase 4 Critical Highlight Pipeline.
- Deploy every Phase 4 class—critical and non-critical—and ensure correct integration with the legacy pipeline.
  - The resulting `financial_statement_pipeline_extraction_job` contains the Critical Highlight Pipeline in one subgraph and the legacy pipeline in another.
- Ensure the new Critical Highlight Pipeline meets the SET SLA: 95% of a batch of 100 uploaded files must complete within 7 minutes; this required repeated performance-optimization iterations.
- Maintain and troubleshoot the ML pipeline for A005 and T007, including bug fixes, backports, cache validation, and Tika-server concurrency investigation.
- Run and analyze 126-file test sets, including cold-cache runs and critical ML-pipeline processing-time measurements.
- Update the AR/AN Engineering Design Document, support SIT/UAT readiness and issue triage, and hand over the work to Ong.
- Delete previous manual deployments of gpt-5.4 in Azure by Best and properly update set-dsp-iac-azure to deploy gpt-5.4

## Repositories modified

The following are repositories Hans modified or studied for Phase 4. Start with the implementation and deployment repositories; the API repository is included because its response speed was benchmarked even though the branches were not progressed.

| Repository | Scope to hand over | Evidence |
| --- | --- | --- |
| [`thinkingmachines/set-dsp-uc4`](https://github.com/thinkingmachines/set-dsp-uc4) | ML-pipeline fixes, A005/T007 wiring, Tika concurrency, cache identifiers | PRs #561, #563, #565–567, #574 |
| [`thinkingmachines/set-dsp-k8s`](https://github.com/thinkingmachines/set-dsp-k8s) | Development/UAT cache prefixes and `AR_AN_SENSOR_RUN_KEY_INCLUDE_DATE` configuration | PRs #519, #522, #524–529 |
| [`thinkingmachines/set-dsp-de`](https://github.com/thinkingmachines/set-dsp-de) | Data-engineering dependencies and project integration | Modified during Phase 4; inspect Hans’s branches and merged changes |
| [`thinkingmachines/set-dsp-db`](https://github.com/thinkingmachines/set-dsp-db) | Database-related project dependencies and integrations | Modified during Phase 4; inspect Hans’s branches and merged changes |
| [`thinkingmachines/set-dsp-output-api`](https://github.com/thinkingmachines/set-dsp-output-api) | API-response speed benchmarking | Hans created branches and studied/benchmarked the repository; the work was not proceeded with |
| [`thinkingmachines/set-dsp-iac-azure`](https://github.com/thinkingmachines/set-dsp-iac-azure) | Azure OpenAI, APIM, and Document Intelligence Terraform infrastructure; GPT-5.4 deployment and APIM subscription-key preservation | GPT-5.4 deployment work and the APIM subscription replacement fix; inspect the latest merged PRs and the repository README before operating |

Before changing any repository, inspect the latest merged PRs, Hans’s branches, deployment configuration, environment-specific cache settings, and the current CI/deployment runbooks.

### Azure infrastructure handover

- Read the [`set-dsp-iac-azure` Terraform README](https://github.com/thinkingmachines/set-dsp-iac-azure/blob/develop/terraform/README.md) before planning or applying infrastructure changes.
- The repository has separate Terraform roots for `staging` (the DEV Azure environment) and `production`. Do not assume that the Terraform directory name matches the application environment name.
- The CodeBuild workflow obtains environment configuration from AWS Systems Manager Parameter Store and runs Terraform for the selected `TF_ENV`. The environment-specific `terraform_tfvars` value must contain the APIM subscription identifier required by the module. Never copy secret values into this skill or into pull requests.
- The GPT-5.4 deployment is defined in `terraform/modules/gptstack/openai.tf`. The current configuration uses model version `2026-03-05` and environment-specific capacity. Review the Terraform plan before applying.
- The APIM subscription is intentionally preserved. The resource uses a fixed `subscription_id`, `prevent_destroy`, and an `api_id` lifecycle ignore for the harmless `openai-api` versus `openai-api;rev=1` representation difference. If a plan says that `openai_sub` must be replaced, stop and investigate before applying; replacement regenerates the APIM key and can break callers until the managed secret is updated.
- After an infrastructure deployment, verify both Azure OpenAI regional accounts and the managed APIM endpoint. Then verify the application secret through the approved secret-management procedure without displaying or recording the key.

## Project files to review

Google Drive search results do not reliably expose a per-user edit history. The files below are project artifacts referenced by calendar or Slack; confirm authorship and the latest revision before listing them as “modified by Hans.”

| Type | File | Why it matters |
| --- | --- | --- |
| Google Doc | [SET DSP Phase 4 Project Journal](https://docs.google.com/document/d/1SY2kIniZnjzuroqL0vfenzV6d_qjk-1Qzwqhh74Agvk) | Project decisions and running history |
| Google Doc | [AR/AN Engineering Design Document](https://drive.google.com/file/d/1cyBrTsdmPcUmGNuJHI54mRh8YYvjiGLb) | Engineering-design handover; ensure access to the editable source, not only this exported copy |
| Google Sheet | [Phase 4 SIT & UAT Issue Log](https://docs.google.com/spreadsheets/d/1LUIv3f5QTb_Yg4nwaHZGqZBmJTjJKrTm24flMfA_dRE) | Current defects, owners, and test status |
| Google Sheet | [SET DSP Retainer Operation Master Sheet](https://docs.google.com/spreadsheets/d/1xpLQ7PNg8NwZaJDsC2ADgxt8d1qwUNMqDh_BGOXA6J4) | Operational tracking and references |
| Google Slides | [Phase 4 SIT & UAT Kick-off](https://docs.google.com/presentation/d/1Z-PLA5i2wycCSvYX31rRgufUhSPhi3GFUb9kKQU2C_k) | SIT/UAT scope, timeline, and test expectations |
| Google Slides | [Phase 4 MLE Onboard](https://docs.google.com/presentation/d/1sBCF258VGo_DctVXwEZsIGwwbH9Pcxh-6S5dzZeCRRQ) | System and onboarding context |

### Non-dev dataset verification context

The non-dev dataset used for the Phase 4 SIT/UAT ingestion investigation was exported from the [Phase 4 SIT & UAT Issue Log Google Sheet](https://docs.google.com/spreadsheets/d/1LUIv3f5QTb_Yg4nwaHZGqZBmJTjJKrTm24flMfA_dRE/edit?gid=718933744#gid=718933744).

At the end of SIT, SET informed the team through Cake that five files in the 24-file dataset would be replaced. The five replacement files were not yet uploaded for the UAT verification. Rows marked `SET Note = อัพโหลดเพิ่ม on 1 Sep` in the working export represent those deferred uploads. Treat the note as dataset context and confirm the current upload status before checking them.

When the listed filename does not match the object uploaded by DE, verify by `(Symbol, Year, Quarter)` using the `verify-de-ingestion` skill. In the completed investigation, six missing rows had corrected symbols in `Remark`: `JKN → JMT`, `MAX → MBAX`, `PRIME → PRIN`, `SMK → SMT`, and `TURTLE → TVDH` for both quarters. The corrected verification matched all 24 uploaded files.

The generalized procedure is maintained in the marketplace skill at `plugins/verify-de-ingestion/skills/verify-de-ingestion/SKILL.md`, with its detailed procedure in that skill's `references/verification-procedure.md`.

## UAT preparation status — 25 August 2026

This section records the handover status and remaining work as of 25 August 2026. UAT is planned to start on 31 August 2026.

### Handover items for Ong

- Hold the second handover session with Ong before 4 September 2026.
- Use the updated [SET DSP Phase 4 - SIT&UAT Prep Checklist](https://docs.google.com/spreadsheets/d/1XdvQTw1fYHeosTnN_z-eV5pSr19MrXBZCz-t2KKUr_U/edit?gid=1636977096#gid=1636977096) for UAT cleanup.
- Track the fix for failing Tika in [set-dsp-uc4 PR #563](https://github.com/thinkingmachines/set-dsp-uc4/pull/563).
- Track the A005 and T007 Phase 4 wiring in [set-dsp-uc4 PR #567](https://github.com/thinkingmachines/set-dsp-uc4/pull/567).
- Track the updated cache identifiers in the `main` branch for SIT. Update the cache identifiers again for UAT using [set-dsp-uc4 PR #574](https://github.com/thinkingmachines/set-dsp-uc4/pull/574) as the reference.
- Track the UAT fix for the ingestion concurrency limit being stuck at 50 instead of 100, as in DEV, in [set-dsp-k8s PR #532](https://github.com/thinkingmachines/set-dsp-k8s/pull/532).
- Track the removal of Best's manual GPT-5.4 Azure deployment and the Azure IaC deployment change in [set-dsp-iac-azure PR #69](https://github.com/thinkingmachines/set-dsp-iac-azure/pull/69).
- Track the Azure CLI installation fix in [set-dsp-iac-azure PR #70](https://github.com/thinkingmachines/set-dsp-iac-azure/pull/70).
- Track the Azure APIM key preservation fix for Terraform runs in CodePipeline in [set-dsp-iac-azure PR #71](https://github.com/thinkingmachines/set-dsp-iac-azure/pull/71).

### Remaining tasks before UAT starts

- Bump the cache identifier versions in the [set-dsp-uc4 `main` branch](https://github.com/thinkingmachines/set-dsp-uc4/tree/main).
- Raise a PR against the [set-dsp-k8s `uat` branch](https://github.com/thinkingmachines/set-dsp-k8s/tree/uat) to refresh the cache prefix for a cold-cache UAT run and set `AR_AN_SENSOR_RUN_KEY_INCLUDE_DATE=false`.

### Remaining tasks during the first week of UAT

- Verify that all non-DEV dataset files were uploaded, especially newly uploaded files.
- Check for UAT issues and record the affected files, runs, and owners.
- Measure file processing time and compare the results with the Phase 4 SLA. Use the marketplace skill `get_critical_processing_time` for the canonical per-file timing workflow.

## Additional references
- Refer to the file set-dsp-phase-4-references.md for more general information about the SET DSP Phase 4 project and all links to Github repositories, Jira board link, and slack channel link.

## Handover checklist

1. Confirm which PRs and Hans-created branches have merged, remain open, or must be closed; include `set-dsp-output-api` branches that are explicitly not proceeding. (done)
2. Walk Ong through `financial_statement_pipeline_extraction_job`, including the Critical Highlight and legacy-pipeline subgraphs and the class-deployment path. (done)
3. Record the active cache-key/prefix configuration for development, SIT, and UAT; include rollback values. (done)
4. Re-run or locate the latest 126-file results and the critical ML-pipeline timing report. State whether the 95th-percentile SLA—100 files completed within 7 minutes—is currently met. (done)
5. Review the AR/AN EDD with Ong and point to the canonical editable document. (done)
6. Review open items in the SIT/UAT Issue Log and name Ong or another explicit owner for each Hans-owned item. (done)
7. Post the handover summary, Ong’s ownership, and escalation contacts in `#set-dsp-phase-4` before 31 August 2026. (done)

## Updating this skill

- Update the planned end date if staffing changes the assignment.
- Keep `set-dsp-output-api` marked as benchmark/study work unless implementation resumes.
- Add a Drive file only after checking its version history or activity pane for Hans’s edits.
- Keep environment secrets, credentials, and private production data out of this skill; link to approved internal runbooks instead.
