# Business-rule register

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
