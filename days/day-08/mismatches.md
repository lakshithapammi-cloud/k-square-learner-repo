# Where the IT guide and the systems do not match

## Mismatch 1: Finance payment units

- **Guide:** The FinPay file describes the amount column as rupees.
- **Evidence:** Search for Meena's policy number:

  ```bash
  grep MM-POL-23310 finance-drop/premiums_paid_2026-12-22.csv
  ```

  ```text
  MM-POL-23310,2026-27,1845000,10/06/2026,FP-88103
  ```

  The value 1845000 is in paise. Dividing by 100 gives 18450 rupees. The corrected program, `python3 pull_claim.py C-1204`, displays Rs 18,450 and a cover of Rs 5,00,000, without the warning.
- **Impact:** Without the conversion, the amount displayed would be Rs 18,45,000. A handler would see an incorrect premium, one hundred times too large and even greater than the cover in this example.

## Mismatch 2: A policy date in CustomerHub

- **System:** CustomerHub compared with PolicyMaster.
- **Guide:** The copied start date in CustomerHub is always up to date, so the two systems can be used interchangeably.
- **Evidence:** `python3 pull_claim.py C-1208` shows the following:

  | Field | Result |
  |---|---|
  | CustomerHub start date | 2021-10-01 |
  | PolicyMaster start date | 01/10/2026 |
  | Incident date | 2026-11-20 |
  | Waiting period for joint replacement | 24 months |
  | Amount claimed | Rs 3,40,000 |

  The difference is in the actual year, not simply the date format. The guide identifies PolicyMaster as the trusted source for the policy itself, so 1 October 2026 is the policy start date to use.
- **Impact:** From the CRM date, the waiting period would appear to have ended on 1 October 2023. From the official start date, it ends on 1 October 2028, after the incident. A decision based on the wrong copy might result in an ineligible payment of Rs 3,40,000. The program only reports whether the three basic screening conditions are met.

## Mismatch 3: PolicyMaster request limit

- **System:** PolicyMaster.
- **Guide:** All users combined can make 60 calls in one minute.
- **Evidence:** Run the supplied test twice with a quiet period between the runs.

  ```bash
  python3 check_limit.py
  sleep 60
  python3 check_limit.py
  ```

  | Run | Calls answered | Refusals | First refusal |
  |---|---:|---:|---|
  | 1 | 10 | 5 | Call 11 (429) |
  | 2 | 10 | 5 | Call 11 (429) |

  Both tests show `TOO MANY CALLS. TRY LATER.` from call 11 onward, rather than allowing the stated 60 calls.

- **Impact:** The service reaches its observed limit after ten successful calls in a minute. With approximately 25 handlers and branch offices using it too, even a small burst of incoming claims could affect other users. HTTP 429 means the request was refused due to the call limit, not that the policy is missing. The integration needs controlled request timing and delayed retries agreed with IT.
