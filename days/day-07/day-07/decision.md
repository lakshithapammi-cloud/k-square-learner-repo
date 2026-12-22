# COO decision memo

## Recommendation: CHANGE

Keep developing the claims workflow for a limited handler trial, but do not use it to decide live claims until a person can reconcile the source documents and the system enforces that verification.

### What worked and what needs attention

1. The queue helps the handler identify actionable work quickly: ready claims are sorted by waiting hours, while missing-document cases sit in their own queue.
2. The decision actions respect the sample process: C-1210 cannot be approved while incomplete, and C-1204 goes to Prakash instead of straight to Approved.
3. The critical correction is independent bill verification. C-1204's AI draft agrees with the claimed Rs 1,45,000, but the real source in the made-up documents gives Rs 1,30,350. The difference is Rs 14,650. The revised demo keeps that warning visible through the decision screen.

### Before investing in the real implementation

| Question | Response |
|---|---|
| Is turnaround time one of the company's top five priorities? | Ask the COO to confirm its priority alongside accuracy and customer outcomes. |
| Can the COO authorise the new supervisor rule? | Confirm with claims operations and risk/compliance that the COO has the necessary authority and agree the threshold before using it. |
| Is the change aimed at the biggest delay? | Yes, provisionally. Day 6 Query 4 found 77 minutes spent working and 116 minutes spent waiting per complete claim, totalling 193 minutes. Waiting accounts for approximately 60%, so removing an unnecessary supervisor wait is more useful than focusing only on data entry. Verify this again in the pilot. |

### Outcome statement

**Reduce average elapsed claims processing time (work plus waiting, calculated the same way as Day 6) from 193 minutes to no more than 145 minutes for claims without missing documents by 15 February 2027, without allowing unresolved bill discrepancies, missing documents or missing required supervisor sign-off at final approval.**

The worksheet estimate is 193 − 17 minutes (no retyping) − approximately 41 minutes (no supervisor for claims at or below the limit) = approximately 135 minutes. The proposed 145-minute target includes a ten-minute margin, so it does not assume the full estimated saving. The target and date are suggested for discussion, not confirmed commitments or measured improvement.

Use the same Day 6 measurement method on the pilot's complete claims, and review all pilot approvals for bypassed checks.

### Three requirements for the first real implementation

- Queue claims by status; prioritise the oldest ready claim and show missing documents for incomplete cases.
- Compare the original source amount to the claim and the AI draft, and keep the discrepancy visible until a human resolves it before real approval.
- Enforce the approval rules on the server as well as in the interface, including supervisor routing above Rs 1 lakh and required reasons on rejection or send-back.

### Prototype boundaries

All ten claims and AI answers are prewritten examples. Nothing persists after refresh. The app has no live AI calls, real document receipt or email service, role authentication, audit log, policy verification or Finance integration. It demonstrates decisions in memory only. The source total matcher reads a small set of explicit text patterns; unreadable scans require a human. There is no real reconciliation gate or stored reason history.

The next step is to run the same tasks with two actual handlers and agree the pilot target and verification rules before moving to live data.

*Numbers: Day 7 task/decision worksheet (193, 17, approximately 41 minutes); Day 6 Query 4 notes (156 complete claims, 77 minutes work and 116 waiting). The Day 6 raw log was not part of this ZIP; no fresh SQL query is claimed.*
