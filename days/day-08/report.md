# Day 8 field report: Meridian's systems

## 1. Summary for the COO

- Test data from all four sources now appears together in the claim summary.
- Three simple rules identify whether a claim can move to assessment: its status, the policy's status and the recorded premium.
- The IT guide differs from actual test responses in three important areas.
- Each business fact needs a reliable source, especially the date used to determine coverage.
- The screening tool supports handlers; it does not approve payments.

## 2. The four systems, in one line each

- **ClaimDesk:** Tracks the claim and its progress.
- **CustomerHub:** Holds the customer's contact record.
- **PolicyMaster:** Provides the original policy details and conditions of coverage.
- **FinPay:** Supplies the nightly list of recorded premium payments.

Source: the IT guide and `python3 pull_claim.py C-1204`.

## 3. The three mismatches, and why they matter for claims

| Finding | Evidence and business risk |
|---|---|
| Incorrect money unit | The MM-POL-23310 CSV row shows 1845000; after conversion, C-1204 shows Rs 18,450. The guide says rupees, which would overstate the premium 100 times. Commands: `grep MM-POL-23310 finance-drop/premiums_paid_2026-12-22.csv` and `python3 pull_claim.py C-1204`. |
| Disagreeing start dates | C-1208 shows 1 October 2021 in CustomerHub but 1 October 2026 in PolicyMaster, despite the guide saying they agree. This could change the eligibility decision. Command: `python3 pull_claim.py C-1208`. |
| Lower shared limit | The guide says 60 per minute; two tests showed 10 answers, then 5 refusals (HTTP 429). An unrestricted claims tool could interrupt the work of other users. Command: `python3 check_limit.py`. |

## 4. Trusted sources

The guide assigns policy responsibility to PolicyMaster, so its start date takes priority. Sneha's C-1208 knee replacement occurred on 20 November 2026. The original policy began on 1 October 2026 and its joint replacement waiting period is two years, ending on 1 October 2028. The copied 2021 date could lead to an incorrect payment of up to Rs 3,40,000. The basic OK does not evaluate that waiting period. Source: the task briefing, IT guide and C-1208 claim pull.

Use ClaimDesk for claim status, CustomerHub for the phone number and the FinPay file for recorded premiums.

## 5. What we still need from IT

Confirm the finance unit, the official date source and the safe shared request limit. Agree a recovery procedure for a delayed finance file or refused policy call and request read-only test access until 6 January 2027.
