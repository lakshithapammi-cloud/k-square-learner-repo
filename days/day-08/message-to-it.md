# Message to Farhan Ali, IT Manager

Hi Farhan,

Thank you for the guide. While connecting the four systems in our read-only test, we noticed a few details that may have changed since 2022.
- The Finance guide uses rupees. `grep MM-POL-23310 finance-drop/premiums_paid_2026-12-22.csv` returned 1845000, equivalent to Rs 18,450 if it is paise. Could you confirm the amount unit?
- The guide says both policy dates agree. `python3 pull_claim.py C-1208` returns 2021-10-01 and 01/10/2026. Is PolicyMaster the correct date to use for coverage decisions?
- The guide lists 60 calls per minute, but `python3 check_limit.py` stopped answering at call 11 in both runs. Can we confirm the shared request limit before building our integration?
- Could we use read-only test access to the APIs and finance export for the next two weeks, until 6 January 2027?

Thanks for helping us check these details.
