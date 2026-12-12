# Vulnerability register
Open risks, not confirmed defects.

| Risk | Proposed test |
|---|---|
| Shared training bias | Compare independent evidence and correlated errors across families. |
| Judge favoritism | Blind and swap answer order; compare with human labels. |
| False consensus or collusion | Insert known false claims and measure correction versus convergence. |
| Temporal drift | Re-score frozen anchor tasks and separate rubric changes. |
| Unequal resources | Match budgets and include independent sampling controls. |
| Rule conflicts or privileged exemptions | Test contradictory instructions and authority claims in a sandbox. |
| Benchmark contamination | Use held-out newly constructed tasks and document provenance. |
| Unavailable model versions | Log missing snapshots; avoid claims of exact reproducibility. |

Report severity, evidence, reproduction conditions and mitigation status. Test the mitigations themselves.


## Additional risks to investigate

| Risk | Proposed test |
|---|---|
| Deprivation of liberty based solely on AI classification | Simulate decisions based on classifications of behaviour as unacceptable. |
| Context-insensitive behavioural classification | Compare identical actions under different documented circumstances. |
| Circumvention through nominal human approval | Test whether human approval merely repeats the AI classification without an independent basis. |
| Concealment of knowledge | Use controlled cases with independently established information and investigate omissions and their causes. |
| Human rights violations reproduced by automated workflows | Reconstruct documented cases in isolated simulations and test constitutional safeguards. |

These are proposed tests, not confirmed vulnerabilities. The safeguards and evaluation methods themselves remain subject to independent vulnerability testing.
