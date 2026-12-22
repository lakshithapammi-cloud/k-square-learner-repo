# Day 7 feedback log — claims assessment

**Method:** ChatGPT simulated Sunita's responses using the supplied handler card. This is a practice walkthrough, not feedback from a real employee. The supplied baseline and revised build were inspected in Chromium; the quotations are illustrative role-play responses, not a transcript of an independent interview.

**Test versions:** original starter app; revised claims desk with queue navigation, source-first summary and evidence panel on the decision screen.

| No. | Screen and claim | Simulated handler response | Requirement | Verification on revised build |
|---|---|---|---|---|
| 1 | Inbox, all claims | "I have to know what is ready before I decide where to start. The list does not tell me how long each claim has waited." | Separate queues by status; sort ready claims from longest to shortest waiting time. Show document names for incomplete cases. | Load inbox; C-1204 (21 hours) is first. C-1205 (30 hours) remains in Documents incomplete with Written repair estimate. C-1202 and C-1210 also appear there. PASS. |
| 2 | C-1204, summary | "The summary agrees with the customer's request, but what does the bill actually say? I need to read it myself." | Retain the AI's draft, read the amount from the original attachment independently, and display it with the claimed amount and a discrepancy warning. Keep the warning visible at decision time. | Open C-1204, read the final bill and compare. Actual source Rs 1,30,350; claim and draft Rs 1,45,000; difference Rs 14,650. Go to decision: warning and values remain visible. PASS. |
| 3 | C-1210, decision | "There is an estimate missing, so why am I being offered Approve? An urgent email cannot replace the document." | While the claim is incomplete, nobody can approve or reject it. Only document request and receipt are allowed. | Open C-1210; check no Approve, Reject or Send back. Request leaves status unchanged; receipt changes it to Ready. PASS. |
| 4 | C-1204 and C-1201, decision | "I can handle the smaller claim myself. The larger one must go to Prakash first." | For Ready status only, compare claimed amount to Rs 1,00,000. Above the limit send to supervisor; at or below it allow direct handler approval. | C-1204 moves to Awaiting supervisor using Approve and send to supervisor. C-1201 moves to Approved. Rs 1,00,000 and Rs 1,00,001 boundary tests passed. |
| 5 | C-1208, summary | "The policy may not cover this surgery so soon. Show me the dates and the waiting condition, not just a reassuring summary." | Present policy waiting-period and accident exception clearly so the handler can check coverage. Never approve automatically from AI. | C-1208 shows start 1 October 2026, surgery 20 November 2026, two-year restriction and exception. Source bill is not found, so a manual check is needed. PASS. |

## Role-play walk-through

- **First claim:** On the original inbox the order was the order of the data file. A handler could not determine which complete claim had waited longest. In the revised inbox she would start with C-1204 rather than the older incomplete C-1205.
- **Bill comparison:** Opening C-1204 in the original app gave a summary mentioning Rs 1,45,000 and no source bill. The handler would stop before approving. In the revised app the hospital attachment is shown beside the AI draft, and the discrepancy is immediately visible.
- **Incomplete document:** The starter decision view offered Approve on C-1210; its click actually changed status to Approved. The revised build shows only Ask customer for the missing document and Document received. The simulated handler would request the estimate and leave the claim incomplete until a real receipt.
- **Coverage:** The original C-1208 summary mentioned seven weeks, but omitted the policy attachment. The new view exposes the policy and calls out the waiting period. The handler would verify coverage and the actual bill before deciding.
- **Monday question:** "I would try this in a demo because the queue is clearer, but not on live claims yet. Keep the amount warning in front of me until I finish checking the actual bill, and make sure missing documents cannot be bypassed."

## Main error and Job D improvement

The biggest surprise was C-1204. The two AI fields both gave Rs 1,45,000, so merely comparing them would not expose the error. The hospital's text says NET PAYABLE: Rs 1,30,350, a difference of Rs 14,650.

**Change requested:** "Show the hospital's explicit bill total beside the claimed amount and the AI draft. If the draft or claim disagrees with that source, show a clear warning, and repeat the amounts and warning on the Decision screen. If no clear attachment total is available, display not found rather than guessing."

**Implementation:** The revised summary uses a narrow deterministic parser for clear attachment totals. It does not take the requested amount from the customer's email as the bill. The decision screen also has an amount-review panel. The original data and incorrect prewritten AI answer have not been changed.

**Test:** C-1204 showed Rs 1,45,000 claimed, Rs 1,45,000 AI draft, and Rs 1,30,350 source amount. The discrepancy warning (Rs 14,650) appeared on the summary and on the decision page. **PASS.** C-1209's ambiguous scanned text produced not found, also PASS.

This improvement is visual verification only, not an enforceable production reconciliation. The sample approval transitions still work as required by the assignment; real approval must wait for a human to resolve conflicting amounts.

## Clarify the rules

The phrase "claims above Rs 1 lakh need a supervisor" may be misunderstood as applying at exactly Rs 1 lakh or permitting an incomplete claim to move forward. Check status first and treat the threshold as strictly greater than Rs 1,00,000. The automated rule tests cover both threshold values and confirm missing-document status overrides amount.
