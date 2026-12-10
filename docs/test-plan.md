# Test plan and specifications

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
