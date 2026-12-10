# Viva preparation

Both members should be able to explain and modify every major path; ownership is a work plan, not an excuse to skip the other module. Use actual code and test output during the viva after implementation.

| Module | Explain / live change | Edge case and test to demonstrate | Common failure |
|---|---|---|---|
| Per-diem and FX (BR-01/02/04) | Rate lookup by grade/city; Instant ordering; multiply day, meal and breakfast factors; change one rate in policy table. | 12:00, 14:00, exactly 8h, date line, INR 562.50 example. | Adding reductions or using local-date ordering across zones. |
| Expense policy (BR-03/05/10) | Evidence then cap/mode adjudication; change taxi rate in one policy constant. | GST absent, cap+1, 500/10000 thresholds, 500km air. | Applying exception to unrelated evidence failures. |
| Lifecycle and approval (BR-08/11/12) | Guarded state transitions, role checks, audit event; change threshold with matching tests. | Unauthorized actor, cancellation after travel, extension >2 days. | Skipping manager/department head approval or illegal transition. |
| Advance and late claim (BR-06/07) | Estimate, 80%/100000 bound, outstanding advance block, deadline classifier. | Day 15/16/30/31 and second advance. | Wrong comparison boundary or ambiguous clock. |
| Settlement and recovery (BR-09) | Show final allowed - advance, salary cap and residual-cents reconciliation. | Installment above 25% salary cap. | Losing or double-counting a cent. |
| Command/report adapters | Parse/validate without leaking format into domain; show trace to rule ID and stable output ordering. | Duplicate IDs, missing field, invalid amount. | Hardcoding sample outputs or changing domain rules in formatter. |

**Practice calculation (illustrative, not official output):** G3, class A daily INR 2500, half-day, meal and included breakfast gives 2500 x 0.5 x 0.5 x 0.9 = INR 562.50 (BR-01/02/04). For a valid INR 1000 taxi line with 40 stated km, cap is INR 720 and INR 280 is disallowed (BR-05), subject to evidence requirements. For final allowed INR 9000 and advance INR 10000, payable is INR -1000 and salary recovery totals INR 1000 (BR-09). Be ready to explain which examples depend on open clarification items.

**Five-minute demo plan for Week 4:** 0:00 architecture and rules; 0:45 registration/trip; 1:30 boundary and exception; 2:30 claim approval and statement; 3:30 advance/settlement/recovery; 4:15 tests, traceability and known limitations. Record only after functionality exists.
