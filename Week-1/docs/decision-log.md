# Decision log

| ID | Status | Decision / reason | Revisit trigger |
|---|---|---|---|
| D-01 | Accepted from brief | Week 1 contains documentation only; production implementation waits for explicit approval. | Approval for Week 2. |
| D-02 | Proposed | Java 17, Maven, JUnit 5, BigDecimal, java.time, CLI; Apache Commons CSV only if official formats justify it. Minimal dependencies aid viva explanation. | Team confirmation / official format. |
| D-03 | Proposed | Keep domain and calculations independent of command-file parser and formatter; pure policy functions where possible. | Official input/output examples. |
| D-04 | Proposed | Monetary internal calculations use BigDecimal decimal strings, exact intermediate values, and HALF_UP to 2 decimal places at published line/day/settlement boundaries; reconcile residual cents in final installment. | Official expected outputs or finance instruction. |
| D-05 | Proposed | Preserve raw claimed amounts, intermediate factors, reasons and audit events; never mutate historical decisions silently. | Output format and retention requirements. |
| D-06 | Proposed | Apply evidence checks before travel-mode and lodging caps; only a specific authorized exception waives a mode violation; only finance head may authorize a bounded override. | CL-13 and official precedence. |
| D-07 | Proposed | For same-date trips use the >=8-hour rule as exclusive; compare Instants, then use explicit zone for local-day rules. | CL-02 and official examples. |
| D-08 | Proposed | Use stable ordering by command index, trip ID and expense ID for reproducible output and audit. | Official ordering expectations. |
| D-09 | Proposed | Keep advance, reimbursement and salary recovery as separate ledger movements with exact reconciliation. | CL-14/16. |
| D-10 | Supplied requirement | Use a command-line interface; do not introduce Spring Boot, React, Angular, a graphical dashboard, cloud deployment, AI/ML or unnecessary frameworks. Do not introduce a database unless the official specification requires one. Do not invent official sample formats or expected outputs. | Revisit only if the official specification changes. |
| D-11 | Proposed team design | Use in-memory repositories and keep parser/output adapters replaceable. This storage and architecture choice is not itself an official business rule. | Team confirmation and official input/output files. |

The design baseline is dated 10 December 2026. “Proposed” entries are not implemented or approved policy.
