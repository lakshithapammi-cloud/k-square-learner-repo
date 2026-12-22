# Field report — Day 7 | Claims assessment prototype

**Meridian Mutual — 22 December 2026**  
**Prepared as a practice draft for learner review.**

## 1. Recommendation to the COO

Change the prototype before committing it to live work. The revised queue puts complete claims first, with separate lists for missing documents and supervisor review. The simulation revealed that the AI can confidently repeat an incorrect amount, so seeing the original source is essential. The decision page now retains the amount warning as the handler moves through the workflow. Validate the changes with two real handlers before deployment; the role-play here used ChatGPT and fictional claims.

## 2. What was shown

- [Inbox](01-claims-inbox.png): oldest ready claim first, waiting hours and separate queues with missing-document details.
- [Summary](02-ai-summary.png): customer documents alongside a labelled AI draft and independent bill-total comparison.
- [Decision](03-decision.png): permitted actions based on status and the supervisor limit, with an amount review at decision time.

## 3. Corrections and verification

| Handler role-play concern | Required change | Revised test |
|---|---|---|
| Hard to select the right first claim | Sort only ready claims oldest-first | C-1204 at top; incomplete cases separate — pass |
| Cannot trust the repeated amount | Check the attachment separately; show a mismatch through decision time | C-1204 discrepancy Rs 14,650 shown on both screens — pass |
| Approval offered with missing papers | Remove decision buttons until documents received | C-1210 only document actions — pass |
| Large claim needs Prakash | Route ready claims above Rs 1 lakh to supervisor | C-1204 Awaiting supervisor; C-1201 Approved — pass |
| Waiting period easy to overlook | Show the two-year policy waiting period and exception | C-1208 coverage warning visible — pass |

## 4. Incorrect AI answer

The AI draft and claimed amount for C-1204 both show Rs 1,45,000. The original hospital bill says Rs 1,30,350. That is Rs 14,650 lower. The prototype compares an explicit source total independently and keeps the discrepancy visible; the production version needs a mandatory check by the handler before approval.

## 5. Outcome to measure

Reduce average processing time (working time plus waiting) from 193 minutes to 145 minutes or less for complete claims by **15 February 2027**, without approvals that bypass bill reconciliation, document completeness or supervisor sign-off.

The target is tentative: 193 − 17 − 41 ≈ 135 minutes estimated, with ten minutes of margin. The Day 6 notes report 77 minutes of work and 116 minutes of waiting; reducing avoidable waits is the main opportunity.

## 6. AI-assisted improvement

The starting summary showed the AI amount without the underlying attachment. The most useful correction request was: "Show the hospital's explicit bill total beside the claimed amount and the AI draft. If the draft or claim disagrees with that source, show a clear warning, and repeat the amounts and warning on the Decision screen. If no clear attachment total is available, display not found rather than guessing."

The corrected app passed 17 browser checks and four rule checks. The screenshots are from the running revised prototype. Statuses and document receipts are simulations; no real money, messages or personal data are involved. The proposed target date and actual usability still need client confirmation.
