# Requirements traceability matrix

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
