# Day 8 – notes for review and practice

## Policy checks

The updated program gets the claim first. Its customer ID and policy number allow requests to the customer and policy systems. The policy number also links a row in the nightly finance file.

The new policy_problems function produces a list with one reason for each failed check: claim not ready, policy not active or no premium row. The main function prints a single STOP message with all the reasons, or OK if the list is empty. This prevents a handler from having to fix one problem at a time.

The Finance amount is divided by 100 to convert from paise to rupees. Integer storage in the smallest unit avoids many rounding problems with money. The sample exercise uses whole-rupee values.

## Test cases to reproduce

| Claim | Expected screening decision |
|---|---|
| C-1204 | OK; received 2026-11-06; premium Rs 18,450 |
| C-1201 | OK |
| C-1202 | STOP – Documents incomplete |
| C-1203 | OK |
| C-1206 | OK |
| C-1208 | OK for basic screening only |

C-1203 includes Suresh Joshi (father) under Members covered. Before approving a health claim, compare the patient's actual identity to that list, which the current script does not do. The C-1208 script also does not compare the treatment with its waiting-period rule.

## Sources and connections

A system of record is the official source responsible for certain data. CustomerHub's copied policy start date could become wrong through delayed synchronization, failed updates or manual edits. These are potential explanations, not proven causes. Consult PolicyMaster for the original policy dates and conditions.

CRM means customer relationship management, such as CustomerHub. An ERP (enterprise resource planning system) manages business processes such as accounting, for example tracking premiums. PolicyMaster is a legacy system: an older service still in regular use.

Nightly file drops need checks for lateness, missing files, incorrect columns and currency units. Ask Finance for an approved replacement export or an API if the file drop changes. A missing row is not proof of an unpaid same-day premium.

## Rate limiting

HTTP 429 is a refusal because too many requests have been made. Unlike a 404, it does not mean the requested record does not exist. Rate limits protect shared systems from overload; a new integration should avoid immediate repeated requests after a refusal, and IT should agree on a shared request budget.

## Completing Day 8 personally

Review the code and the generated local test evidence, reproduce the commands in your own Cloud Shell, and make sure you can explain each finding. Add your own name to the IT message if needed. Submit your work through your fork and complete the AI Companion conversation. Stop the stand-ins when done.
