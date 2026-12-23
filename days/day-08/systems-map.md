# Meridian's systems map

This map uses the IT guide for ownership and access information and the read-only claim pulls for observed data. The connection ladder is: official API (1), approved database copy (2), scheduled file drop (3), screen automation as a last resort (4).

## ClaimDesk

- **What it holds:** Claim number, linked policy and customer IDs, claim type, amount requested, incident and receipt dates, and claim processing status.
- **Trusted source for:** The original claim details and its status.
- **Owner (who says yes to access):** Claims Operations; ask the IT team for technical access.
- **How we connect (ladder step and how):** Step 1. Read its JSON API using `GET /claims/{claim_id}`; `GET /claims` lists claim IDs.
- **How fresh is the data:** We see the current stored record. A handler records changes manually; there is no stated guarantee about how soon that happens.
- **Does the IT guide match what you saw?** Yes, for the tested claims. C-1202 shows its dates and Documents incomplete status.
- **Exit plan:** Ask Claims Operations to confirm the changed API or provide an approved read-only copy. If current records are unavailable, refer the claim for a manual check.

## CustomerHub

- **What it holds:** Customer identity, city, telephone number, customer-since date and policies with copied start dates.
- **Trusted source for:** Customer identity/contact information as recorded in the CRM.
- **Owner (who says yes to access):** Sales and Service.
- **How we connect (ladder step and how):** Step 1. `GET /customers/{customer_id}` over the web API; the response is JSON.
- **How fresh is the data:** The customer record as returned when requested. The guide does not specify a synchronization interval for copied policy fields, and at least one copy is incorrect.
- **Does the IT guide match what you saw?** Contact details and policy links are available. However, C-1208 proves the copied policy start date is not always the same as the source.
- **Exit plan:** Arrange an approved customer export if the current API cannot be used. Never substitute the copied policy date for the authoritative date; continue verifying policy facts in PolicyMaster.

## PolicyMaster

- **What it holds:** Original policy number, holder, product, ACTIVE or other status, start date, insured amount, covered people and waiting-period rules.
- **Trusted source for:** The contract details and policy coverage.
- **Owner (who says yes to access):** Underwriting. Raghav Iyer is the technical contact in the IT guide.
- **How we connect (ladder step and how):** Step 1. Read-only web service at `GET /policy?no={policy_no}`. Its reply is XML, a tagged text format; it uses DD/MM/YYYY dates.
- **How fresh is the data:** The stored policy as returned at request time. Successful test calls took approximately one second; a busy service may refuse requests.
- **Does the IT guide match what you saw?** The response format agrees with the guide. Two runs of `python3 check_limit.py` gave ten answers and five refusals each; the documented 60-call limit does not match the observed ten-call limit.
- **Exit plan:** Share one controlled request queue, wait when receiving HTTP 429, and reuse recent reads only for an IT-approved time. If the interface changes, ask Underwriting for a supported read-only source. Keep claims for manual assessment when policy data is unavailable.

## Finance file (from FinPay)

- **What it holds:** One row per premium receipt, including policy number, period, amount, paid date and receipt number.
- **Trusted source for:** Recorded money received up to the file's reporting date.
- **Owner (who says yes to access):** Finance.
- **How we connect (ladder step and how):** Step 3. Read the newest dated CSV in `finance-drop/`, because the guide says FinPay does not provide an API to other teams.
- **How fresh is the data:** The guide says the previous day's complete file arrives at 2 am. Today's payments become available tomorrow. The exercise file is dated 22 December 2026.
- **Does the IT guide match what you saw?** The file and columns match; the money unit does not. The MM-POL-23310 row contains 1845000 paise, equivalent to Rs 18,450.
- **Exit plan:** Validate the file date, required columns and amount unit. Flag missing or delayed exports to Finance and do not guess payment status. Request a supported read-only service or replacement file format if the drop is retired.

## The decision: one trusted source for each piece of data

| Piece of data | Trusted source | Why |
|---|---|---|
| Claim status | ClaimDesk | This is where the claims team updates the status. |
| Customer's phone | CustomerHub | It is the contact record maintained by Sales and Service. |
| Policy start date | PolicyMaster | It contains the original policy, while the other date is only a copy. |
| Premium paid | Finance file from FinPay | It shows received payments and receipts, subject to its nightly update schedule. |
