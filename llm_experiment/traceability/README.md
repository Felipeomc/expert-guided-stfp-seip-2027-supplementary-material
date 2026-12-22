# Traceability

The files in this directory connect the retained response to the released computational evidence.

- `response_selection_record.md` documents the predefined first-complete-valid-response rule and the validation of responses 1--3.
- `response_1_evaluator_records.csv` contains the sixteen evaluated response-1 teams and their AE/AT/AC components. Its `response_file` field uses the public filename instead of an absolute local path.
- `response_1_teams.csv` provides one compact record per project with the selected developer identifiers.
- `computational_evaluation_crosswalk.csv` identifies the row for every P1--P16 team in `06_RQ4_Direct_LLM_vs_Calibrated_GA.xlsx`, sheet `LLM Results`.
- `practitioner_second_round_crosswalk.csv` releases all 40 later V2 comparisons in sanitized form and links each blind team code to its experimental origin.
- `practitioner_evaluation_status.md` documents the restricted original workbook, its SHA-256, the sanitization boundary, and the identical-composition control.

No practitioner response was inferred from aggregate manuscript counts.
