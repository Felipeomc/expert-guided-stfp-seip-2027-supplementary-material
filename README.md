# Supplementary Material

**Expert-Guided Software Team Formation in Practice: An Optimization Approach, Practitioner Validation, and Lessons Learned**

This repository contains the public evidence package for the paper. It supports inspection and numerical recalculation of the released results. It does not enable complete end-to-end regeneration because individual-level organizational profiles, the collaboration graph, temporary-chat identifiers, and hidden web-interface state are restricted or unavailable.

## Package structure

- `01_GA_Calibration_Adaptive_Racing.xlsx`: GA calibration evidence.
- `02_RQ1_Surrogate_Fidelity.xlsx`: surrogate-to-BN fidelity evidence.
- `03_RQ2_MILP_vs_Calibrated_GA.xlsx`: MILP reference and GA comparison.
- `04_RQ3_Historical_Backtest_2025.xlsx`: historical backtest evidence.
- `05_RQ4_Algorithmic_Baselines.xlsx`: refined algorithmic baselines.
- `06_RQ4_Direct_LLM_vs_Calibrated_GA.xlsx`: direct-LLM versus calibrated-GA computational comparison. Absolute local paths have been replaced by repository-relative paths; experimental values are unchanged.
- `07_RQ5_Practitioner_Validation_.xlsx`: first blinded practitioner round. The nineteen comparisons involving the earlier contaminated LLM condition are excluded from the reported results.
- `08_RQ5_TeamPlus_Followup.xlsx`: formative TeamPlus follow-up.
- `09_Historical_Profile_Availability.csv`: historical-profile availability summary.
- `STFP_MILP_Formulation.pdf`: mathematical formulation.
- `Supplementary_Material__SEIP_Felipe_.pdf`: current clean camera-ready supplementary material.
- `llm_experiment/`: prompt, neutral requirements, original responses, public sanitization record, and traceability files for the leakage-controlled LLM condition.
- `MANIFEST.sha256`: SHA-256 hashes for every released file in this repository snapshot.

## LLM experiment

The `llm_experiment` directory records the three temporary ChatGPT Web executions performed on 27 August 2026 using the displayed interface label `GPT-5.6 Sol` and reasoning mode `High`. The first complete structurally valid response was retained in full before AE/AT/AC scoring. Response 2 is preserved without repair even though it is invalid JSON; response 3 is valid but unused.

The 510-profile input and collaboration graph are not publicly released because they contain individual-level organizational evidence and relationship information. Public restriction records and SHA-256 hashes are provided in `llm_experiment/inputs/`.

## Practitioner evidence boundary

`07_RQ5_Practitioner_Validation_.xlsx` documents the earlier blinded round after excluding the contaminated LLM comparisons. The later V2 review is released as the sanitized forty-row `llm_experiment/traceability/practitioner_second_round_crosswalk.csv`. The original filled workbook remains restricted because it contains project and client names, dates, descriptions, and detailed organizational requirements. Its hash and the sanitization boundary are documented in `llm_experiment/traceability/practitioner_evaluation_status.md`; no response was reconstructed from manuscript counts.

## Reproducibility boundary

The workbooks and released LLM provenance support result inspection, recomputation from released rows, and verification of the response-selection rule. Exact repetition of the web-interface executions is not possible without the restricted inputs and unavailable interface state.

## Contact

For questions about this material, contact the corresponding author.
