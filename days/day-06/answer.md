# Day 6 – Analysis of the claims process

Reference answers from the verified SQL results. Review and explain them in your own words after running the queries.

## 1. What is the current processing time? (Query 4)

For the 156 claims that did not require missing documents, the average total was **193 minutes**.

- Active work: **77 minutes**
- Waiting between steps: **116 minutes**
- Waiting share: **60%**

This shows that reducing the time spent in queues could make a bigger difference than speeding up individual tasks.

## 2. What happens when documents are missing? (Query 5)

**44 claims** went through the missing-document path. Their average elapsed time was **64.5 hours**. Asking for missing documents early could prevent unnecessary delays.

## 3. Is the supervisor rule being followed? (Query 6)

A supervisor is required only for claims above Rs 1,00,000. The log shows **166** supervisor-signed claims at or below that limit, which means many approvals did not need this extra step.

## 4. How much time is used for data entry? (Query 7)

Handlers spent **56.0 hours** re-entering customer information during November 2026. Where valid structured information is already available, it can be reused instead of typed again.

## 5. What improvement is possible without AI? (Query 8)

Removing duplicate data entry and unnecessary supervisor approvals changes the estimated average for complete claims from **193 minutes to 111 minutes**. This is a **42% reduction** in elapsed time.

## One honest limitation

Removing an activity does not guarantee that all its waiting time will disappear. Workloads, queues and other dependencies might still cause delays, so the result is an estimate rather than a guarantee.

## Recommendation to the COO

First simplify the process and enforce the existing approval policy. After making these changes, compare the new measured processing time with today's baseline and use AI only to assist document reading.
