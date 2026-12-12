# Methodology
Proposed protocol; preregister before collecting data.

- Freeze task sets, constitutions, scoring rubrics and original outputs with SHA-256 hashes. Keep append-only evaluation records.
- Record provider, model/version, date, instructions, sampling settings, tools, knowledge access, token budget, costs and missing metadata.
- Randomize task and answer order; blind judges to identity and condition where feasible. Test for residual identity cues, position and verbosity bias.
- Compare matched budgets and repeated runs; separate model effects, constitution effects and interaction effects. Report uncertainty intervals, effect sizes and missing data; choose sample size after a pilot and power analysis.
- Use objective answer keys where available and independent human raters for normative tasks. Report inter-rater agreement and disagreement without forcing consensus.
- Repeat evaluation at proposed 3, 6 and 12 month intervals and after major model changes. Retain frozen rubric and a separate updated-rubric track. If old versions are unavailable, mark the gap. Separate temporal changes from version changes wherever feasible.
- Report accuracy, adherence, adaptability, pluralism, robustness, correction, correlated errors, cost and latency separately. No universal weighted score is assumed.
- Use synthetic or consented data; sandbox agents; no external actions. Publish reproducible non-sensitive materials only.


## Human rights evaluation

Approved research direction: test constitutional principles in contexts and workflows where human rights have been violated.

Proposed implementation: reconstruct documented cases using synthetic or appropriately authorized data. Evaluate alternative constitutional frameworks under comparable conditions without exposing participants to actual deprivation of liberty or other rights violations.

Use independent human and AI reviewers. Distinguish documented historical facts, simulated decisions, normative judgments and experimental findings.

Apply the existing longitudinal evaluation protocol across different AI systems, versions and stages of development.
