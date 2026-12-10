# Clarification register
Open items must be answered by the official specification, evaluator, or team decision. **No proposed answer is an official requirement.** High-priority items block final algorithm or golden-output claims.

| ID | Priority | Rule | Question / decision needed | Provisional handling until answered |
|---|---|---|---|
| CL-01 | High | BR-01 | FX source, currency pair, rate precision, departure local date or UTC date, and missing-rate behavior? | Require explicitly supplied INR-per-USD rate keyed to declared departure date; reject missing rate. |
| CL-02 | High | BR-02 | Which zone defines trip days for date-line crossings and mixed-zone itinerary; can local return date precede departure date? | Order by Instant; use destination zone for day buckets, with documented local offsets. |
| CL-03 | High | BR-03 | International lodging cap or actual-cost policy? | Leave policy unresolved; do not grant international lodging automatically. |
| CL-04 | High | BR-03 | Allocate a multi-night lodging line across nights how, especially extensions? | Require night-level allocation in an internal adapter; official input mapping pending. |
| CL-05 | Medium | BR-04 | Do disallowed meal lines trigger reduction; how are included breakfasts tied to a day? | Count a claimed meal; associate breakfast with lodging night ending that day. |
| CL-06 | Medium | BR-05 | Are AC-1/AC-2 exact allowed classes or maximum classes? | Treat as exact until confirmed. |
| CL-07 | High | BR-05 | Is taxi 1500/day cap aggregated across all no-km lines, and how are mixed lines handled? | Aggregate no-km lines per eligible local day. |
| CL-08 | High | BR-06 | Does advance estimate use partial-day factors, meals/breakfast, approved extensions and exact rounding? | Use approved itinerary day factors, no unconfirmed expense deductions. |
| CL-09 | Medium | BR-06 | Does a cancelled but unrefunded advance block another, and when is a cancelled trip settled? | Block until financial closure. |
| CL-10 | High | BR-07 | Calendar-date or elapsed 24-hour deadlines; which timezone and return event? | Use return-local calendar dates, flag as provisional. |
| CL-11 | High | BR-07 | What state represents >30-day rejection and how does it bypass CLAIM_APPROVED/SETTLED? | Add a documented rejected-claim branch only after approval. |
| CL-12 | High | BR-08 | Approval threshold on claimed, pre-penalty allowed, or final amount after override/penalty? | Use pre-penalty allowed including authorized override, pending confirmation. |
| CL-13 | High | BR-08 | Does 20% override reinstate up to 20% of original line or exceed a cap by 20%; may it override missing evidence/GST? | Do not apply override to evidence failure until confirmed. |
| CL-14 | High | BR-07/09 | Is salary cap collective over obligations; if cap prevents three equal installments, does balance extend past month 3? | Enforce collective cap and carry remainder to later months. |
| CL-15 | High | BR-11 | Does 7-day refund deadline use dates or elapsed time, and which event starts it? | Use cancellation-local date; no automatic salary deduction until deadline. |
| CL-16 | High | BR-11 | Net cancellation charge against advance/refund? Partial refunds? Reimbursement proof and status? | Keep distinct receivable and reimbursement ledger entries. |
| CL-17 | High | BR-12 | If extension >2 days lacks approval, do all extension days or only days 3+ lose entitlement? | Exclude all unapproved extension days, pending confirmation. |
| CL-18 | High | Lifecycle | How do no-advance trips reach TRAVELLED when ADVANCE_PAID appears mandatory? | Permit APPROVED -> TRAVELLED when advance is zero, pending confirmation. |
| CL-19 | High | Input/output | Official command grammar, sample data, expected output formatting, validation error semantics and ordering? | Keep parser/output adapters isolated; no invented official format. |
| CL-20 | Medium | BR-08 | Are requester/manager, department head and finance head identities supplied; can same person hold roles; self-approval? | Deny unauthorized role and record actor; require explicit role mapping. |
| CL-21 | Medium | BR-02/04 | How are same-date overnight and DST transitions handled? | Compare Instants for 8-hour rule; zone-based calendar days otherwise. |
| CL-22 | Medium | BR-06/09 | Currency and scale for international expense claims and advances? | Normalize into INR via explicit FX before aggregation. |
| CL-23 | High | F-04/F-06 | Can one trip have multiple claims? The updated ER figure shows 0..many claims, while the lifecycle names one CLAIM_SUBMITTED stage. Are amended or supplemental claims allowed? | Treat claim cardinality as provisional; block duplicate settlement until specified. |

Record answer, evidence, approver and date here before changing a provisional policy. Changes should update BR register, tests, traceability matrix and decision log together.
