# Leakage-controlled direct-LLM condition

This directory documents the direct-LLM condition reported in the paper. Three temporary ChatGPT Web executions were performed on 27 August 2026 with the displayed interface label `GPT-5.6 Sol` and reasoning mode `High`. The interface did not expose an immutable model snapshot, system prompt, sampling settings, seed, token usage, cost, temporary-chat identifier, or other hidden state.

## Released artifacts

- `prompt/prompt_exact.txt`: exact zero-shot prompt used in all three executions.
- `inputs/project_requirements_P1_P16.json`: neutral requirements and team sizes supplied to the LLM.
- `inputs/sanitization_manifest.json`: public derivative of the contemporaneous sanitization manifest.
- `inputs/developer_profiles_RESTRICTED.md`: description and hash of the restricted 510-profile input.
- `inputs/collaboration_graph_RESTRICTED.md`: description and hash of the restricted collaboration graph.
- `responses/response_1_raw.txt`: first complete structurally valid response; retained in full.
- `responses/response_2_raw_invalid.txt`: invalid-JSON response; discarded in full and preserved without repair.
- `responses/response_3_raw_unused.txt`: structurally valid response; unused under the predefined selection rule.
- `traceability/response_selection_record.md`: contemporaneous response-selection record.
- `traceability/response_1_evaluator_records.csv`: evaluator records for the sixteen response-1 teams; the absolute local response path was replaced by the released filename.
- `traceability/response_1_teams.csv`: compact project-to-team map extracted from the evaluator records.
- `traceability/computational_evaluation_crosswalk.csv`: locations of the sixteen teams in the computational workbook.
- `traceability/practitioner_second_round_crosswalk.csv`: sanitized row-level record of all forty later V2 practitioner comparisons.
- `traceability/practitioner_evaluation_status.md`: provenance, restriction, and validation notes for the original filled practitioner workbook.

## Selection rule

The same prompt and inputs were used in all three executions. The predefined rule selected the first complete, structurally valid response before examining AE, AT, AC, GA results, historical teams, or practitioner judgments. Response 1 was retained in full. There was no repair, per-project selection, or combination across responses.

## Restricted inputs

The developer-profile input and collaboration graph are not released because pseudonymized individual-level competence, project-history, and relationship evidence may still support re-identification. Their counts, transformations, limitations, and SHA-256 hashes are documented in `inputs/`.

## Human-evaluation evidence

The later V2 practitioner review is released as a sanitized forty-row crosswalk. The original filled workbook remains restricted because it contains project and client names, dates, descriptions, and detailed requirements. The crosswalk preserves the blind team codes, team origins, raw five-category responses, and normalized results needed to reproduce the reported subgroup counts.
