# Employee Travel and Per-Diem Claims Engine

**Week 1 Design Document, 10 December 2026**

**CHRIST (Deemed to be University)**  
**Organization: 10 SECONDS**  
**Team ID: CS-066; Problem Statement ID: PS-059; Section: 6BTIOT**  
**Active members:** Anubhav Gurung (2462505); Barath C G (2462507)  
**Team allocation: provisional pending official confirmation. Avni Behl (2462506) is detained.**

This document is the Week 1 design baseline. Official command files and expected outputs are pending. All proposed decisions and unresolved business rules are labelled; no production implementation or test execution is claimed.

## Contents

The Word edition contains an automatic, page-numbered table of contents. Section headings and numbered exhibits below are the common content source for all three editions.

## 1. Executive summary and problem statement

The proposed system accepts a command file and produces deterministic decisions for employee travel, per-diem, expenses, approvals, advances, cancellation, extensions, settlement and salary recovery. The core engineering concern is rule correctness: an apparently successful run can still pay or recover the wrong amount. Every financial result must retain source amounts, rule IDs, reason codes and audit events so that a student can explain it during a viva and a reviewer can reproduce it. The official command grammar and expected output examples will be provided in Week 2.

Manual or loosely structured travel claims risk inconsistent policy enforcement, unauthorized approval, missed receipts, incorrect date boundaries and unreconciled salary deductions. This design separates input parsing, domain transitions, financial policy and reports so each can be tested without relying on a UI or database.

## 2. Objectives, scope and quality goals

The engine will register employees/cities, manage trip states, calculate daily entitlement, adjudicate each expense line, enforce approvals, issue bounded advances, apply submission penalties, settle balances, schedule recovery and report department spending. It will include international time zones and explicit FX rates. Multi-city travel and corporate-card matching are isolated stretch goals. A command-line file interface is the only planned interface. No Spring, database, dashboard, cloud service or AI feature is justified by the brief.

Rubric priorities: business correctness (40), domain design (20), validation/edges (15), tests (10), quality/Git (5), viva/presentation (10). Target evaluation is 100/100, never guaranteed. Correct and documented partial behavior is preferable to an incorrect complete-looking calculation. Both members must be able to modify their own and integrated work in a viva.

## 3. Technology selection and architecture

**Proposed stack:** Java 17 for records/enums and a stable runtime; Maven for repeatable builds; JUnit 5 for parameterized and integration tests; BigDecimal for money; java.time ZonedDateTime and Instant for civil time versus chronology; Commons CSV only if official input warrants it; Git for genuine history; Mermaid for reviewable text diagrams. The team must confirm the stack. No production dependency is installed in Week 1.

The command adapter validates syntax and maps official file fields into domain commands. The coordinator calls lifecycle/authorization and financial policy services. Repositories are simple in-memory collections unless the official specification changes. Settlement and audit form append-only logical records; report projections read these records. Parsing and output formatting are adapters, allowing official sample formats to be adopted without changing policy logic.

**System architecture:** [Mermaid source](diagrams/system-architecture.png)  
[Editable Mermaid source](diagrams/system-architecture.mmd).  
`Command file -> validation/adapter -> coordinator -> lifecycle + finance -> repositories/audit -> statement/report adapter`.

## 4. Requirements

**Functional F-01 to F-10:** employee registration; city registration; travel request; guarded lifecycle; per-trip-day entitlement; expense-line validation; ALLOWED/CAPPED/DISALLOWED classification with reasons and amounts; manager/department/finance approval and exception authorization; advance, penalty, settlement and salary recovery; detailed claim statements and monthly department spend. The [traceability matrix](requirements-traceability-matrix.md) maps all ten to design and test specifications.

**Non-functional N-01 to N-07 (proposed):** deterministic output for identical ordered commands; exact decimal reconciliation; fail-fast validation without partial mutation; auditable actor/time/rule events; modular policy changes; readable code and tests for individual viva; no credentials or personal financial data in Git. Performance target is linear in commands plus claim lines for ordinary in-memory data; no unprovided throughput promise is made.

## 5. Domain model and lifecycle

**Identifiers and enums:** EmployeeId, CityId, TripId, ClaimId, ExpenseId; EmployeeGrade G1-G6, CityClass A/B/C, TravelMode, ExpenseCategory, ExpenseStatus, TripStatus, ApprovalRole. Money is a value object containing currency and BigDecimal; it prohibits negative amounts where the domain requires a nonnegative claim and refuses mixed-currency arithmetic. Department is a stable identifier/name. City includes country and class. Employee includes name, grade, department, base city, manager and monthly basic salary.

TravelRequest owns origin/destination, departure, approved return, actual return, purpose, mode, status and references to approvals, advance, extensions and cancellation. ExpenseClaim owns submission time and lines; ExpenseLine owns category, claimed amount, invoice/evidence, date and optional distance/class details. DailyPerDiem records base rate, factors and allowed amount. Policy/FxRate are immutable snapshots or effective-date lookups; a decision stores the version/rate used. Approval, PolicyException and FinanceOverride preserve actor, role, target and time. Settlement, SalaryRecovery and RecoveryInstallment are ledger views, not overwritten totals. AuditEvent records attempts and successful transitions.

Relationships: [domain Mermaid](diagrams/domain-model.png)  
[Editable Mermaid source](diagrams/domain-model.mmd), [UML class Mermaid](diagrams/class-diagram.png)  
[Editable Mermaid source](diagrams/class-diagram.mmd). Avoid one class per arithmetic operation; use focused services around policy, lifecycle, approval and settlement. Keep records immutable where practical and validate construction.

The supplied path is REQUESTED -> APPROVED -> ADVANCE_PAID -> TRAVELLED -> CLAIM_SUBMITTED -> CLAIM_APPROVED -> SETTLED. CANCELLED is reachable only before TRAVELLED. A trip without an advance and a >30-day rejected claim have no complete path in the supplied sequence. The [state diagram](diagrams/trip-state-machine.png)  
[Editable Mermaid source](diagrams/trip-state-machine.mmd) draws **proposed** branches and labels CL-18/CL-11; these cannot be treated as official until resolved. Every transition requires valid current state, authorized actor and an AuditEvent. Repeated or failed commands cannot quietly duplicate payment.

## 6. Architecture and design diagrams

The six figures below are the images embedded in the updated Word document. Each has a corresponding editable Mermaid source in `docs/diagrams/`. Word remains the primary editable design document; the PDF is exported from it. Figures specify component boundaries and message order; the rule and clarification registers determine policy semantics.

![Figure 1. System architecture](diagrams/system-architecture.png)  
[Editable Mermaid source](diagrams/system-architecture.mmd)

![Figure 2. Entity relationship diagram](diagrams/domain-model.png)  
[Editable Mermaid source](diagrams/domain-model.mmd)

![Figure 3. UML class diagram](diagrams/class-diagram.png)  
[Editable Mermaid source](diagrams/class-diagram.mmd)

![Figure 4. Travel lifecycle state diagram](diagrams/trip-state-machine.png)  
[Editable Mermaid source](diagrams/trip-state-machine.mmd)

![Figure 5. Claim processing sequence](diagrams/claim-processing-sequence.png)  
[Editable Mermaid source](diagrams/claim-processing-sequence.mmd)

![Figure 6. Financial settlement sequence](diagrams/settlement-sequence.png)  
[Editable Mermaid source](diagrams/settlement-sequence.mmd)

## 7. Calculation methodology

The [business-rule register](business-rules.md) is the authoritative transcription of BR-01 through BR-12, including domestic/international rates, lodging caps and strict boundaries. No number in the proposed pipeline supersedes it. The following ordering is a design proposal requiring CL-02/05/12/13 and official expected outputs:

| ID | Rule in the supplied brief |
|---|---|
| BR-01 | Domestic per-diem follows class A/B/C and grade G1-G6 rate matrices; international USD 50/75/120 converts at departure-date FX. |
| BR-02 | First-day departure before noon is full, otherwise half; last-day return after 14:00 is full, otherwise half; intermediate days full; same-date absence >=8 hours earns half, below 8 earns zero. |
| BR-03 | Lodging above nightly class/grade cap is CAPPED; missing GST invoice number makes it DISALLOWED. |
| BR-04 | Any claimed meal reduces that day's per-diem 50%; included breakfast reduces it a further 10%; factors multiply. |
| BR-05 | Air allowed for G3+ or >500 km; train AC-2 for G1-G2, AC-1 for G3+; taxi caps INR 18/km or INR 1500/day without km; line-specific manager exception may waive mode violation. |
| BR-06 | Advance <=80% of estimated per-diem plus lodging cap, capped at INR 100000; only after approval; second advance blocked while previous trip unsettled. |
| BR-07 | Within 15 days no penalty; days 16-30: 10% of allowed amount; after 30: reject and recover advance in three monthly installments subject to cap. |
| BR-08 | Approval up to INR 25000 manager, through INR 100000 add department head, above INR 100000 add finance head; finance head alone may override disallowed line up to 20% original amount. |
| BR-09 | Payable = final allowed - advance; reimburse positive, recover negative; each monthly deduction <=25% basic salary and remainder rolls forward. |
| BR-10 | Expense >INR 500 needs receipt; >INR 10000 also needs payment proof; absent evidence disallows. |
| BR-11 | Cancel only before TRAVELLED; advance refund due within 7 days or salary recovery begins; BUSINESS airfare cancellation charge reimbursable to 50% fare. |
| BR-12 | Extension >2 days needs reapproval; unapproved extension days earn no per-diem and related lodging is disallowed. |

The rate and lodging-cap matrices, together with open interpretation questions, remain in the business-rule register. These summaries preserve the supplied rules without silently resolving the ambiguities.

1. Validate command syntax, IDs, references, actor, trip state, dates and nonnegative monetary input.
2. Determine approved trip-day eligibility from Instants and explicit civil-time zone; separate same-date duration rule from first/last-day rules (BR-02/12).
3. Look up grade, destination class/country and departure-date FX; calculate base per-diem (BR-01).
4. Multiply by partial-day factor, then meal factor, then breakfast factor (BR-02/04). For the supplied illustration, `2500 x 0.5 x 0.5 x 0.9 = INR 562.50`.
5. For each expense, check GST/receipt/payment proof; then mode and caps, preserving claimed and denied amounts (BR-03/05/10). A manager exception references one line and a mode violation only. Finance-head override is separately bounded and audited (BR-08); evidence override scope is open.
6. Sum allowed per-diem and expenses; apply late penalty on the allowed amount for days 16-30 or reject after day 30 (BR-07). Determine approval chain using confirmed threshold basis (BR-08).
7. Subtract paid advance once. Positive payable is reimbursement; negative payable is a recovery obligation. Schedule monthly amounts under the 25% salary cap and carry the balance; preserve exact reconciliation (BR-09).

Use BigDecimal from strings. Proposed rounding: retain exact intermediate decimal products; use HALF_UP at published day and line amounts and at final settlement; allocate residual cents to the last installment so schedule sums exactly. The official samples may require a different rounding point. The invariant is `finalAllowed - advance = reimbursement - recoveryObligation`, with one nonzero side, and `sum(posted installments) + outstanding = recoveryObligation`. Never use float or double for money. The [claim](diagrams/claim-processing-sequence.png)  
[Editable Mermaid source](diagrams/claim-processing-sequence.mmd) and [settlement](diagrams/settlement-sequence.png)  
[Editable Mermaid source](diagrams/settlement-sequence.mmd) diagrams show the intended call flow.

## 8. Validation, authorization and audit

Reject duplicate employee, trip or expense IDs; missing references; invalid grade/class/category/state; negative amounts or salaries; malformed time, impossible chronological order, missing FX and unsupported currency. Detect overflow/invalid scale explicitly. Required evidence uses `> INR 500` and `> INR 10000`, not `>=`. Only authorized manager/department/finance roles can sign their respective approval stage; only finance head may grant bounded override. Preserve failed-attempt reason codes. A manager exception does not waive unrelated GST/receipt rules. Report output must show original amount, cap, allowed amount, penalty, advance, payable/recovery and reason/rule IDs. Output grammar remains pending official files.

## 9. Complete business-rule register

The BR-01 through BR-12 text below is reproduced verbatim from the supplied project brief. The brief is the source for this register; proposed interpretations are tracked separately in the [clarification register](clarification-register.md) and [decision log](decision-log.md).

## BR-01– Per-Diem Entitlement

Domestic daily rates in INR:

City Class A:
- G1–G2: 1500
- G3–G4: 2500
- G5–G6: 4000

City Class B:
- G1–G2: 1200
- G3–G4: 2000
- G5–G6: 3200

City Class C:
- G1–G2: 900
- G3–G4: 1500
- G5–G6: 2500

International daily rates:
- G1–G2: USD 50
- G3–G4: USD 75
- G5–G6: USD 120

Convert international per-diem using the supplied FX rate on the departure date.

## BR-02 – Partial-Day Entitlement

- Departure before 12:00: 100%.
- Departure at or after 12:00: 50%.
- Return after 14:00: 100%.
- Return at or before 14:00: 50%.
- Intermediate eligible days: 100%.
- Same-date trips with absence of at least 8 hours: 50%.
- Same-date trips with absence below 8 hours: 0%.

Handle international time zones and date-line crossings explicitly.

## BR-03 – Lodging Caps

Class A:
- G1–G2: INR 3500
- G3–G4: INR 6000
- G5–G6: INR 10000

Class B:
- G1–G2: INR 2500
- G3–G4: INR 4500
- G5–G6: INR 7500

Class C:
- G1–G2: INR 2000
- G3–G4: INR 3500
- G5–G6: INR 5500

Lodging above the applicable nightly cap is CAPPED.

A lodging expense without a GST invoice number is entirely DISALLOWED under the supplied rule.

Record international lodging treatment and multi-night expense allocation as clarification items.

## BR-04 – Meals and Breakfast

If any meal line is claimed on a day, reduce that day's per-diem by 50%.

If lodging includes breakfast, apply a further 10% reduction.

Reductions must stack multiplicatively.

Example:

2500 × 0.5 partial-day factor × 0.5 meal factor × 0.9 breakfast factor = INR 562.50.

Do not combine percentage reductions additively.

## BR-05 – Travel Mode Policy

- Air travel is permitted for G3 and above OR distance greater than 500 km.
- Train AC-2 for G1–G2.
- Train AC-1 for G3 and above.
- Taxi with stated kilometres: maximum INR 18 per kilometre.
- Taxi without stated kilometres: maximum INR 1500 per day.
- Mode violations DISALLOW the expense unless a valid manager exception references that specific expense line.

Manager exceptions must not automatically bypass unrelated receipt or lodging requirements.

Record train-class interpretation and daily taxi aggregation in the clarification register.

## BR-06 – Advance Eligibility

Advance eligibility is limited to 80% of estimated entitlement.

Estimated entitlement consists of per-diem multiplied by eligible days plus lodging cap multiplied by nights.

Maximum advance: INR 100000.

Advance can be paid only after APPROVED.

Block a second advance while any previous trip remains unsettled.

Clarify the precise estimation method for partial days and cancelled trips.

## BR-07 – Late Submission

- Submission within 15 days of return: no penalty.
- Submission on days 16–30: 10% penalty on the allowed amount.
- Submission after day 30: automatic rejection.
- Recover the full advance through three equal monthly salary instalments, subject to applicable recovery constraints.

Clarify whether submission deadlines use calendar dates or elapsed time and how rejected claims are represented in the lifecycle.

## BR-08 – Approval and Overrides

- Claims up to INR 25000: manager approval.
- Claims above INR 25000 and up to INR 100000: manager and department head approval.
- Claims above INR 100000: manager, department head and finance head approval.
- Only the finance head may override a policy-disallowed expense.
- Override amount must not exceed 20% of the original expense line amount.

Clarify whether approval thresholds are evaluated before or after penalties and overrides.

## BR-09 – Settlement and Salary Recovery

Payable = final allowed amount minus advance.

If positive, reimburse the employee.

If negative, recover the outstanding amount from salary.

Monthly recovery must not exceed 25% of monthly basic salary.

Any outstanding amount rolls forward.

Support recovery schedules with exact monetary reconciliation.

Clarify whether the salary recovery cap applies collectively across multiple outstanding obligations.

## BR-10 – Receipt Requirements

- Amount greater than INR 500 requires a receipt flag.
- Amount greater than INR 10000 requires both receipt and payment proof.
- Missing required evidence DISALLOWS the expense.

Apply strict boundary comparisons.

## BR-11 – Cancellation

Cancellation is permitted only before TRAVELLED.

If an advance has been paid, the employee must refund it within 7 days.

Otherwise, salary recovery begins.

Airfare cancellation charges are reimbursable up to 50% of the fare when cancellation reason is BUSINESS.

Clarify the interaction between cancellation reimbursement, advance refund and recovery.

## BR-12 – Trip Extension

An extension exceeding 2 days beyond the approved return requires re-approval.

Unapproved extension days receive zero per-diem.

Lodging associated with unapproved extension nights is DISALLOWED.

Clarify whether all extension days or only days beyond the two-day threshold are disallowed.

## Non-normative lookup summary

| ID | Non-normative design summary | Design consequence and unresolved interpretation |
|---|---|---|
| BR-01 | Domestic per-diem by destination class and grade band; international USD 50/75/120, converted at departure-date FX. | Rate tables below. Missing FX blocks calculation; FX source/date convention open (CL-01). |
| BR-02 | First day before 12:00 full, otherwise half; last day after 14:00 full, otherwise half; intermediate full. Same-date absence >=8h half, otherwise zero. | Same-date rule takes precedence over first/last-day rules (proposed). Instant ordering precedes local-day grouping; date-line convention open (CL-02). |
| BR-03 | Lodging nightly caps by class/grade; over-cap line CAPPED; no GST invoice number DISALLOWED. | Night allocation and international lodging open (CL-03/04). Evidence failure precedes cap. |
| BR-04 | Any meal line on a day reduces that day's per-diem 50%; included breakfast further reduces 10%, multiplicatively. | Day association and whether disallowed meal lines count are open (CL-05). |
| BR-05 | Air allowed G3+ or distance >500 km; G1-G2 train AC-2, G3+ AC-1; taxi with km <=18/km, without km <=1500/day. Mode violation disallows unless line-specific manager exception. | Train class and daily taxi aggregation open (CL-06/07); exception does not waive evidence. |
| BR-06 | Advance <=80% estimated entitlement and <=100000; after approval only; block second advance while prior trip unsettled. | Estimate = per-diem eligible days + lodging cap x nights. Partial-day estimate/cancelled-trip handling open (CL-08/09). |
| BR-07 | Days 0-15 no penalty; 16-30 10% of allowed amount; after 30 reject and recover full advance in three equal monthly installments subject to cap. | Calendar versus elapsed-day clock and rejected lifecycle open (CL-10/11). |
| BR-08 | Up to 25000 manager; >25000 to 100000 manager + department head; >100000 add finance head. Finance head alone may override disallowed expense, <=20% original line. | Threshold basis and override interaction open (CL-12/13). |
| BR-09 | Payable = final allowed - advance; positive reimburse, negative salary recover; monthly recovery <=25% basic salary; remainder rolls. | Collective cap and three-month collision open (CL-14). Reconciliation invariant required. |
| BR-10 | Amount >500 needs receipt; >10000 needs receipt and payment proof; missing evidence DISALLOWS. | Strict `>` boundaries. Receipt flag does not imply GST invoice. |
| BR-11 | Cancel before TRAVELLED only; paid advance refund within 7 days, otherwise salary recovery; BUSINESS airfare cancellation charge reimbursable <=50% fare. | Refund clock and interaction with reimbursement open (CL-15/16). |
| BR-12 | Extension >2 days beyond approved return needs reapproval; unapproved extension days zero per-diem and lodging nights disallowed. | Which days lose eligibility open (CL-17). |

## Domestic daily rates: lookup table

| Class | G1-G2 | G3-G4 | G5-G6 |
|---|---:|---:|---:|
| A | 1500 | 2500 | 4000 |
| B | 1200 | 2000 | 3200 |
| C | 900 | 1500 | 2500 |

International: G1-G2 USD 50; G3-G4 USD 75; G5-G6 USD 120.

## Lodging nightly caps: lookup table

| Class | G1-G2 | G3-G4 | G5-G6 |
|---|---:|---:|---:|
| A | 3500 | 6000 | 10000 |
| B | 2500 | 4500 | 7500 |
| C | 2000 | 3500 | 5500 |

## Amount and status vocabulary

For each expense line preserve **claimed**, **policy maximum**, **allowed**, **disallowed**, **reason IDs**, and **status**. Proposed classification: ALLOWED when allowed equals claimed; CAPPED when 0 < allowed < claimed due to a cap; DISALLOWED when allowed is zero. A finance override must be recorded separately, retaining the original denial and approval audit trail; final status naming is open (CL-13). Never silently overwrite the original claim or reason.

## 10. Worked financial examples

These are illustrative policy calculations, not official sample outputs. Assumptions are stated so each example can be reproduced and revised when the specification arrives.

| Example | Inputs and rule | Calculation | Result and caveat |
|---|---|---|---|
| E-01: partial day, meal and breakfast | G3, class A, departure half-day; a meal is claimed and lodging includes breakfast. BR-01/02/04. | INR 2500 x 0.5 x 0.5 x 0.9. | INR 562.50 per-diem. Meal-day association awaits CL-05. |
| E-02: lodging cap | G3, class A, one night, GST invoice and required evidence supplied; INR 6500 claimed. BR-03/10. | min(INR 6500, INR 6000). | INR 6000 allowed; INR 500 capped. Multi-night rules await CL-04. |
| E-03: taxi kilometres | Valid taxi line INR 1000 for 40 km, with evidence. BR-05/10. | 40 x INR 18 = INR 720 cap. | INR 720 allowed, INR 280 capped; daily aggregation awaits CL-07. |
| E-04: late claim | Allowed amount INR 20000, submitted on day 16 under proposed local-calendar clock. BR-07. | 10% x INR 20000 = INR 2000. | INR 18000 after penalty; deadline clock awaits CL-10. |
| E-05: advance and settlement | Estimated entitlement INR 150000; paid advance INR 100000; final allowed INR 90000. BR-06/09. | min(80% x 150000, 100000) = 100000; 90000 - 100000 = -10000. | INR 10000 recovery obligation, no reimbursement. Estimate method awaits CL-08. |
| E-06: capped recovery | INR 10000 owed; monthly basic salary INR 10000; monthly cap INR 2500. BR-07/09. | A nominal three-way split would exceed INR 2500; schedule 2500, 2500, 2500, 2500. | INR 10000 reconciled in four months under proposed rollover; CL-14 must resolve the three-installment conflict. |

The finance ledger must reconcile `final allowed - advance = reimbursement - recovery obligation` and `posted recovery + outstanding = recovery obligation` at each update. BigDecimal and the provisional rounding policy in D-04 apply to every example.

## 11. Test specifications and validation matrix

Week 1 specifies tests; **none has been implemented or run**. Every future JUnit test name or display name must include requirement/BR ID. Use parameterized tables for boundaries and compare BigDecimal values exactly at declared output boundaries. Golden outputs wait for official files. Aim for >=80 meaningful tests across rules, not duplicate count padding.

## Official mandatory edge cases: eight categories

The project owner confirmed these eight categories on 10 December 2026. The supplied development prompt expanded them into 30 scenarios; only the categories below are identified here as official. These are test specifications, not executed tests.

| Official ID | Rule(s) | Mandatory category confirmed by project owner | Expanded tests |
|---|---|---|---|
| O-01 | BR-02 | Departure exactly 12:00 and return exactly 14:00. | T01, T02 |
| O-02 | BR-02 | Single-day trip with exactly eight hours of absence. | T03 |
| O-03 | BR-03 | Lodging exactly at cap versus one rupee above. | T05, T06 |
| O-04 | BR-02/04 | Meals claimed on departure half-day: half-day per-diem then halved again. | T07 |
| O-05 | BR-07 | Claim submitted on day 15 versus day 16 after return. | T09, T10 |
| O-06 | BR-06 | Advance exactly INR 100000 when estimated entitlement is higher. | T14 |
| O-07 | BR-07/09 | 25% of basic salary is below one scheduled recovery installment. | T16 |
| O-08 | BR-01/02 | International date-line crossing with earlier local return date. | T17 |

## Additional team-defined boundary and validation tests

The 19 scenarios below supplement the official categories. The other 11 T IDs are mapped in the official table. Together the tables retain T01–T30 without duplication or deletion.

| Test ID | Rule(s) | Additional input / condition | Proposed assertion, subject to clarifications |
|---|---|---|---|
| T04 | BR-02 | Same-date 7:59:59 | Zero per-diem. |
| T08 | BR-04 | Meal plus breakfast | Multiply 0.5 x 0.9; sample INR 562.50 with half-day. |
| T11 | BR-07 | Day 30 | 10% penalty. |
| T12 | BR-07 | Day 31 | Reject; recovery scheduled. |
| T13 | BR-06 | 80% estimate equals 100000 | Advance 100000. |
| T15 | BR-06 | Prior trip unsettled | Reject second advance. |
| T18 | BR-10 | Exactly 500 / 500.01 | Receipt not required / required. |
| T19 | BR-10 | Exactly 10000 / 10000.01 | Proof not required / required; receipt still required. |
| T20 | BR-05 | Air exactly 500 / 500.01 km, G1 | Disallowed / allowed if other checks pass. |
| T21 | BR-08 | 25000 / 25000.01 / 100000 / 100000.01 | Manager / +dept / +dept / +finance. Threshold basis awaits CL-12. |
| T22 | BR-08 | Override 20% / 20.01% of line | Permit bound / reject excess, authorized finance role only. |
| T23 | BR-08 | Non-role actor approval | Deny and audit. |
| T24 | Lifecycle | Invalid state jump | Deny, state unchanged, audit reason. |
| T25 | BR-11 | Cancel after TRAVELLED | Deny. |
| T26 | BR-11 | Refund at 7-day boundary / after | Timely / overdue under chosen clock. |
| T27 | BR-12 | Extension exactly 2 / greater than 2 days | No reapproval / reapproval required. Eligibility awaiting CL-17. |
| T28 | BR-01 | Missing FX | Reject calculation with actionable error. |
| T29 | Input | Duplicate employee/trip/expense IDs | Reject duplicate without replacing original. |
| T30 | Input | Negative, NaN-like, invalid scale financial inputs | Reject before calculations. |

## Additional suites and invariants

| Suite | Minimum meaningful scenarios | Core invariant |
|---|---|---|
| Rate matrix | 9 domestic grade-band/class combinations, 3 international bands | Exact table lookup, no cross-band leakage. |
| Evidence and caps | GST missing, receipt/proof missing, taxi per-km/no-km, train class, air exception | `0 <= allowed <= claimed` absent authorized override and explicit accounting. |
| Lifecycle and security | Each legal edge, no-advance branch, cancellation guards, role combinations, replay/duplicate command | Every transition has actor/time/audit; failed command preserves state. |
| Finance | Advance estimates, penalty, positive/zero/negative payable, capped salary months, odd-cent split | Sum(recoveries)+outstanding = recoverable; final allowed-advance = reimbursement-recovery. |
| Time | Cross-midnight, DST, date line, same-date 8h, deadline boundaries | Duration based on Instants; policy days use declared zone. |
| Integration | Complete approved trip, late rejection, cancellation with advance, unapproved extension | No bypass of guard or missing ledger event. |
| Golden output | Official visible samples when supplied | Exact canonical output; no hardcoded fixture values in engine. |

Validation layers: parse syntax -> required fields/enums -> identity and referential integrity -> state/actor guards -> monetary/time invariants -> policy evaluation -> reporting. Tests must assert both amounts and reason codes, including strict boundary comparisons and deterministic ordering. Do not invent passing results.

## 12. Requirements traceability matrix

Status: **designed only**. `Tnn` refers to specifications in the test plan; no automated tests exist yet. `CL` identifies unresolved policy inputs.

| Requirement | Design component | Test specifications | Open item / status |
|---|---|---|---|
| F-01 Employee registration | Employee, EmployeeGrade, Department, registry | T29/T30, registration suite | Input format CL-19; designed |
| F-02 City registration | City, CityClass, registry | T29, rate matrix | CL-19; designed |
| F-03 Travel request | TravelRequest, ZonedDateTime/Instant, mode | T17/T24/T27 | CL-02/19; designed |
| F-04 Lifecycle | TripStatus, transition guard, AuditEvent | T24/T25, lifecycle suite | CL-18/11; designed |
| F-05 Daily per-diem | DailyPerDiem, Policy, FxRate | T01-04/T07-08/T17/T28, matrix | CL-01/02/05; designed |
| F-06/07 Expenses/classification | ExpenseClaim/Line/Status, reason ledger | T05-08/T18-20/T22, evidence suite | CL-03-07/13/23; designed |
| F-08 Approvals/exceptions | Approval, role, PolicyException, FinanceOverride | T21-23, security suite | CL-12/13/20; designed |
| F-09 Advance/penalty/settlement/recovery | Advance, Settlement, SalaryRecovery | T09-16/T26, finance suite | CL-08-16; designed |
| F-10 Statements/monthly report | Read-only report projection | Golden outputs, integration suite | CL-19; designed |
| BR-01 | Rate policy + FX | T17/T28, matrix | CL-01/22 |
| BR-02 | Day eligibility | T01-04/T07/T17 | CL-02/21 |
| BR-03 | Lodging policy | T05/T06, evidence suite | CL-03/04 |
| BR-04 | Per-diem reductions | T07/T08 | CL-05 |
| BR-05 | Mode policy | T20, evidence suite | CL-06/07 |
| BR-06 | Advance service | T13-15 | CL-08/09 |
| BR-07 | Submission classifier | T09-12/T16 | CL-10/11/14 |
| BR-08 | Approval and override | T21-23 | CL-12/13/20 |
| BR-09 | Settlement ledger | T16, finance suite | CL-14/22 |
| BR-10 | Evidence policy | T18/T19 | None for stated boundaries |
| BR-11 | Cancellation | T25/T26 | CL-15/16 |
| BR-12 | Extension | T27 | CL-17 |

## 13. Module ownership and viva readiness

This allocation is **provisional** until both active members approve it. Original member Avni Behl (2462506) is detained; updated official allocation remains pending. No contribution or commit is attributed by this document.

| Member | Proposed area | Rules / integration |
|---|---|---|
| Barath C G (2462507) | Per-diem, partial days, FX, lodging, meals, travel mode, receipts, advances, penalties, settlement and recovery; financial tests. | BR-01 to BR-07, BR-09, BR-10. |
| Anubhav Gurung (2462505) | Registration, repositories, lifecycle, approvals, exceptions, overrides, cancellation, extension, command processing, statements and department reports; lifecycle tests. | BR-08, BR-11, BR-12 and administration. |
| Both | Architecture, design decisions, integration tests, demo, Git review and viva preparation. | Cross-module correctness. |

**Boundary contract:** lifecycle supplies immutable approved itinerary and actor authorization; finance returns line-level adjudications and settlement proposal; lifecycle records approved financial events. Both members review shared interfaces, tests and changes to policy thresholds. Use real Git authorship and meaningful commits only after implementation approval.

The companion `viva-preparation.md` gives a module-by-module explanation guide and five-minute demo outline. Both active members must be able to explain and modify integrated code during individual evaluation.

## 14. Decision log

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

## 15. Clarification register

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

## 16. Four-week roadmap and exit gate

| Week | Exit deliverables | Gate |
|---|---|---|
| 1 - Design | Repository skeleton, all design documents and six Mermaid diagrams, PDF, rule and clarification registers, traceability and test plan. | Review open high-priority rules; explicit approval before Java production code. |
| 2 - Foundation | Maven/JUnit setup, domain values, validation, command adapter using official files, employee/city registration, lifecycle, initial per-diem and expense validation. | Official sample format received or adapters use clearly labelled provisional fixtures. Rule and boundary tests pass. |
| 3 - Completion | Approvals, exceptions, overrides, advances, late claims, cancellation, extension, settlement, salary recovery, claim and department reports; integration tests. | Reconcile amounts and audit events; no unresolved core-rule discrepancy. |
| 4 - Verification | Compare official visible expected results, hidden-case review, complete test run, documentation, 5-minute demo script, viva drills and submission checklist. | Report actual test counts and failures; review every BR ID and Git hygiene. |

