# Proposed module ownership

This allocation is **provisional** until both active members approve it. Original member Avni Behl (2462506) is detained; updated official allocation remains pending. No contribution or commit is attributed by this document.

| Member | Proposed area | Rules / integration |
|---|---|---|
| Barath C G (2462507) | Per-diem, partial days, FX, lodging, meals, travel mode, receipts, advances, penalties, settlement and recovery; financial tests. | BR-01 to BR-07, BR-09, BR-10. |
| Anubhav Gurung (2462505) | Registration, repositories, lifecycle, approvals, exceptions, overrides, cancellation, extension, command processing, statements and department reports; lifecycle tests. | BR-08, BR-11, BR-12 and administration. |
| Both | Architecture, design decisions, integration tests, demo, Git review and viva preparation. | Cross-module correctness. |

**Boundary contract:** lifecycle supplies immutable approved itinerary and actor authorization; finance returns line-level adjudications and settlement proposal; lifecycle records approved financial events. Both members review shared interfaces, tests and changes to policy thresholds. Use real Git authorship and meaningful commits only after implementation approval.
