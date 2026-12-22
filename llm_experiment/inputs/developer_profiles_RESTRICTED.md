# Restricted developer-profile input

The LLM received a private, graph-aligned input containing 510 pseudonymized developer profiles. The source pool contained 512 profiles; two profiles without collaboration-graph nodes were removed to align the candidate pool with the optimization methods.

For the sixteen target projects, 91 direct project-history links were removed from 78 profiles. Other consolidated competence and history fields were preserved, so retrospective organizational evidence remains a limitation.

This file is not publicly released because pseudonymized individual-level competence, role, and project-history evidence may still support re-identification when combined with organizational knowledge.

- Private sanitized input SHA-256: `0029ecbecf512f3a50bdc6d9669aa09618a3c0e4599c97621d821fa293b1d8ff`
- Developers in released-condition input: 510
- Target-project identifiers removed: 16
- Affected profiles: 78
- Removed project-history records: 91

See `sanitization_manifest.json` for the public transformation record.
