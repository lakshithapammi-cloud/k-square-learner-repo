# Day 07 — Designing a Claims Assessment Desk with React

## Introduction

The Day 7 exercise focused on understanding how a claims handler at Meridian Mutual works and improving an insurance claims prototype to support that process. The original application displayed a list of claims, a short AI summary and decision buttons, but important information and approval controls were missing.

The revised prototype uses a blue dashboard with queue navigation, a document-first review screen and an amount-check panel on the decision screen. It was developed using React and TypeScript with AI coding assistance. The ten original fictional claims were retained, feedback was simulated using the supplied handler card, and the improved application was checked in a browser.

---

## 1. Basic Terms

- **Prototype:** An early working version of an application used to demonstrate and test an idea.
- **FDE (Forward Deployed Engineer):** An engineer who works on a client's problem and builds practical solutions based on the client's needs.
- **React:** A JavaScript library for creating interactive user interfaces.
- **TypeScript:** JavaScript with type definitions that help developers identify errors.
- **Component:** An individual part of the interface, such as the claims list or review screen.
- **State:** Data stored by an application while it is running. React updates the interface when the state changes.
- **Props:** Information passed from one React component to another.
- **Bundle:** A compiled JavaScript file containing the code needed to run the application.
- **Business rule:** A condition that determines the actions allowed in a particular situation.
- **Test case:** A scenario containing an input or action and the result expected from the application.

## 2. Insurance Claims Terms

- **Insurance claim:** A request for reimbursement or payment according to the terms of an insurance policy.
- **Claims handler:** The person who reviews claims, checks documents and decides the next action.
- **Claims queue:** A group of claims waiting for a particular kind of work.
- **Ready for assessment:** A claim that can proceed to assessment after the required documents are available.
- **Documents incomplete:** A claim with one or more missing documents.
- **Awaiting supervisor:** A claim that requires a supervisor's decision.
- **Source document:** The original customer document, such as a hospital bill or repair estimate.
- **Amount reconciliation:** Checking differences between the claim, AI draft and original bill, and resolving them before a real approval.
- **Policy waiting period:** The period during which certain coverage is restricted under an insurance policy.
- **Prompt injection:** An attempt to make an AI or application act on instructions contained in untrusted input, such as customer email text.

```text
Claims inbox -> AI draft and source review -> Decision
                                               |
                                   Handler / Supervisor
```

Sunita is the fictional claims handler and Prakash is the fictional supervisor in this exercise.

---

## 3. Working Process

### Step 1: Read the Day 7 assignment

The instructions in the learner repository explain the expected work for five jobs and the field report.

```bash
cd ~/fde/days/day-07
ls
cat task.md
```

| Job | Task |
| --- | ---- |
| A | Complete the build prompt and improve the prototype |
| B | Walk through the prototype from the handler's point of view |
| C | Convert corrections into rules and test cases |
| D | Implement and test an important correction |
| E | Prepare the COO recommendation and outcome statement |

### Step 2: Inspect the starting version

The starter application was reviewed before making changes. The main problems found were:

- The inbox did not distinguish claims that could be processed from those missing documents.
- Waiting hours and the current status were absent from the list.
- The original source document was not visible in the summary.
- Incomplete claims could incorrectly be approved.
- High-value claims could bypass the supervisor.

This showed why checking an existing solution before changing it is important.

### Step 3: Fill the build prompt

The three blank requirements in `build-prompt.txt` were completed. The prompt asks for the oldest ready claim to appear first, the source documents and amounts to be displayed, and high-value ready claims to be routed for supervisor review.

The original ten claims and their prewritten AI answers were kept unchanged.

### Step 4: Improve the claims dashboard

The revised dashboard organizes claims into four different queues. Queue navigation links allow the user to move directly to each group, and the group counts update when a claim changes status.

The original starter version displayed claims mainly in the order of the supplied data. The improved ordering makes it easier for the handler to identify the next actionable claim.

### Step 5: Improve the review and decision screens

The document-first summary displays the original attachment on the left and the AI draft and amount comparison on the right on wide screens. A separate amount-review panel repeats the figures and discrepancy warning on the decision page.

The handler can therefore see an unresolved difference even after proceeding from the summary to the decision.

### Step 6: Record and act on the simulated feedback

The supplied `handler-card.md` was used to simulate Sunita's reactions with ChatGPT. Five corrections were recorded in `feedback-log.md`.

This is a simulated role-play, not feedback collected from a real claims handler. The code and resulting interface were actually tested in Chromium with AI coding assistance.

### Step 7: Document the outcome

The decision memo and field report were prepared in `decision.md` and `report.md`. The three screenshots and test-results file were included in the completed ZIP.

The official AI Companion session and GitHub submission remain learner actions.

---

## 4. Application Structure

The revised React application is divided into individual components, local sample data and a shared function containing the business rules.

| File | Purpose |
| ---- | ------- |
| `prototype-v1/App.tsx` | Controls navigation, claim selection and application state |
| `prototype-v1/components/ClaimsInbox.tsx` | Displays the four queues, counts and claim information |
| `prototype-v1/components/AiSummary.tsx` | Shows source documents, AI draft, amount comparison and coverage warnings |
| `prototype-v1/components/Decision.tsx` | Displays permitted actions and continues showing source amount warnings |
| `prototype-v1/utils/claimRules.ts` | Defines the allowed actions and status transitions |
| `prototype-v1/data/claims.ts` | Original fictional claim data used in React |
| `data/claims.json` | Original ten claim records in JSON format |
| `prototype-v1/style.css` | Blue dashboard theme and responsive layout |
| `prototype-v1/index.html` | Entry point for the browser |
| `prototype-v1/dist/app.js` | JavaScript bundle generated from the source files |

### App.tsx

The main component remembers the list of claims, the current screen and the selected claim using React state. When an action succeeds, the relevant claim status changes and the inbox counts update.

Refreshing the page restores the original sample records because there is no persistent database.

### ClaimsInbox.tsx

The claims list is grouped using status. Each group is sorted in descending order of waiting hours so that the oldest ready claim appears first.

A navigation panel displays the group names, live counts and links to their sections.

### AiSummary.tsx

The original text of the customer attachments is displayed beside the prewritten AI answer. The application attempts to read a clearly labelled total from the attachment and compare it with the claimed and AI draft amounts.

A missing or unreadable total is displayed as `not found`. The source text is shown so that the user can perform a manual check.

### Decision.tsx

The decision screen contains the permitted buttons, current status and claim amount. An amount-review panel displays the claimed amount, AI draft bill and source bill. If the source disagrees, a warning remains visible.

For Reject or Send back, the user must enter a non-blank reason.

### claimRules.ts

The approval rules are checked centrally using the `allowedActions()` function.

```ts
export const SUPERVISOR_LIMIT = 100000;
```

| Claim status | Available action | Result |
| ------------ | ---------------- | ------ |
| Documents incomplete | Ask customer for the missing document | Status remains incomplete |
| Documents incomplete | Document received | Ready for assessment |
| Ready, amount at or below Rs. 1,00,000 | Approve | Approved |
| Ready, amount greater than Rs. 1,00,000 | Approve and send to supervisor | Awaiting supervisor |
| Ready for assessment | Reject with reason | Rejected |
| Awaiting supervisor | Approve | Approved |
| Awaiting supervisor | Send back with reason | Ready for assessment |
| Approved or Rejected | No further decision buttons | Status unchanged |

The document status must be checked first. Only after the claim is ready should the amount be used to determine supervisor routing.

---

## 5. Building the Application

The project contains TypeScript and React source files. esbuild converts these files into the JavaScript bundle needed by the browser.

From the project directory:

```bash
cd prototype-v1
npx --yes esbuild@0.25.12 index.tsx --bundle --platform=browser --format=iife --alias:react=./lib/react-shim.js --alias:react-dom/client=./lib/react-dom-shim.js --outfile=dist/app.js
```

The updated `dist/app.js` was generated successfully. The finished project includes this file and local React libraries, so the application works without installing packages when simply opening the prebuilt version.

### JavaScript verification

```bash
node --check dist/app.js
```

The bundle passed the JavaScript syntax check.

---

## 6. Accessing the Prototype through a Local Web Server

The prototype is a frontend application with local sample data, not a deployed production system. Docker, AWS and Kubernetes are not required.

From the `day-07` folder:

```bash
python3 -m http.server 8080 --directory prototype-v1
```

Open the following URL in a browser:

```text
http://localhost:8080
```

When using Google Cloud Shell, select **Web Preview**, then **Preview on port 8080**.

The application can also be opened directly using `prototype-v1/index.html`. Press `Ctrl + C` to stop the server.

---

## 7. Verifying the Three Screens

### Screen 1: Claims inbox

The initial queue contains ten claims.

| Queue | Claim count |
| ----- | ----------- |
| Ready for assessment | 7 |
| Documents incomplete | 3 |
| Awaiting supervisor | 0 |
| Decided claims | 0 |

C-1204 is the oldest ready claim, waiting for 21 hours. C-1205 has waited 30 hours but appears in the incomplete queue because the written repair estimate is missing.

The group links and counts were verified in the browser.

![Claims inbox with queue navigation](01-claims-inbox.png)

### Screen 2: Source review and AI summary

C-1204 contains an incorrect AI answer that appears reasonable if the actual attachment is not checked.

| Value | Amount |
| ----- | ------ |
| Claimed | Rs. 1,45,000 |
| AI draft bill | Rs. 1,45,000 |
| Actual source bill | Rs. 1,30,350 |
| Amount discrepancy | Rs. 14,650 |

Comparing only the two AI values would miss the difference. Reading the total from the original hospital bill exposes the incorrect amount without changing the supplied AI answer.

The prototype also highlights the waiting-period condition for C-1208 and shows missing source totals as `not found`.

![Source documents and AI draft comparison](02-ai-summary.png)

### Screen 3: Decision and amount review

The decision screen keeps the claim amount, AI draft and source bill visible in a separate amount-review panel.

For C-1204, the Rs. 14,650 discrepancy warning stays visible while the handler reviews the permitted actions. The approval action moves this high-value claim to Awaiting supervisor.

C-1210 cannot be approved while its repair estimate is missing. A document request leaves the status unchanged, and Document received moves the claim to Ready for assessment.

![Decision screen with amount-review panel](03-decision.png)

---

## 8. Handler Feedback and Main Correction

The simulated handler walkthrough helped identify five improvements.

| Claim / screen | Observation | Correction and test |
| -------------- | ----------- | ------------------- |
| Inbox | It was difficult to select the correct claim | Show oldest ready claim first and live queue counts — passed |
| C-1204 | The AI amount did not match the hospital bill | Independently compare source and draft amounts on summary and decision pages — passed |
| C-1210 | Missing repair estimate did not block approval in the original app | Allow only document request and receipt while incomplete — passed |
| C-1204 and C-1201 | Supervisor routing was unclear | High-value ready claims escalate; lower-value ready claims can be approved directly — passed |
| C-1208 | Policy waiting period was not prominent | Display coverage dates, restriction and accident exception — passed |

### Job D: Main improvement

The main issue selected for the alternate prototype was the bill-total discrepancy on C-1204.

The original version displayed a summary with Rs. 1,45,000 but did not show the underlying bill. The revised version reads the clearly labelled hospital bill total of Rs. 1,30,350 from the sample attachment, displays the difference of Rs. 14,650, and repeats the warning on the decision screen.

The browser test confirmed that the warning remains visible in both views.

The correction helps the handler notice the problem. It does not mean the prototype performs a genuine reconciliation or prevents a simulated approval based on that discrepancy. The real application must enforce human reconciliation before final approval.

### Extra coverage check

C-1208 shows a policy start date of 1 October 2026 and surgery date of 20 November 2026. Its policy has a two-year waiting condition for joint replacement, with an accident exception.

The application highlights this information rather than deciding coverage automatically.

C-1209 contains an unclear scanned total. The revised app displays `not found` instead of inventing a number.

---

## 9. COO Decision and Field Report

### Understanding the bottleneck

The existing Day 6 Query 4 notes provided the following values for complete claims:

| Measure | Value |
| ------- | ----- |
| Number of complete claims | 156 |
| Average working time | 77 minutes |
| Average waiting time | 116 minutes |
| Average elapsed processing time | 193 minutes |
| Approximate share spent waiting | 60% |

A large part of the delay comes from waiting, not only the time spent entering and checking data.

### Estimated time saving

```text
Current average           = 193 minutes
Avoided retyping          =  17 minutes
Reduced supervisor waits =  41 minutes
Estimated improved time   = 135 minutes
```

The proposed target for this version is 145 minutes, leaving a ten-minute margin above the estimated improved time.

### Recommendation: CHANGE

The prototype should be improved and tested with actual handlers before committing to a production implementation. The most important requirements are correct source-document verification, blocking incomplete claims and enforcing supervisor approval controls.

**Outcome statement:** Reduce average elapsed processing time from 193 minutes to no more than 145 minutes for claims without missing documents by 15 February 2027, without allowing unresolved bill discrepancies, missing documents or missing required supervisor sign-off at final approval.

The time estimate uses the training worksheet and Day 6 notes. The date and target are proposed for the COO to agree; they are not achieved results. No fresh Day 6 SQL query was run for this exercise.

### Completed project documents

| File | Content |
| ---- | ------- |
| `build-prompt.txt` | Completed instructions for building the prototype |
| `feedback-log.md` | Simulated handler feedback, five corrections and test cases |
| `decision.md` | Recommendation, outcome and conditions for rollout |
| `report.md` | Field report for the COO |
| `test-results.txt` | Recorded verification results |
| `01-claims-inbox.png` | Actual screenshot of the alternate inbox |
| `02-ai-summary.png` | Actual screenshot showing the source comparison |
| `03-decision.png` | Actual screenshot showing the decision and amount panel |

---

## 10. Testing and Prototype Limitations

### Browser verification

Playwright was used by the coding assistant to open the updated application in Chromium, interact with the screens and verify the results.

Commands to repeat the tests from the Day 7 directory:

```bash
python -m pip install playwright
python -m playwright install chromium
python test_prototype.py
node test_rules.mjs
```

The rule tests require Node.js 22.18 or newer.

### Recorded results

| Feature checked | Result |
| --------------- | ------ |
| All ten claims shown | Pass |
| Ready claims sorted oldest-first | Pass |
| Separate incomplete queue and missing-document names | Pass |
| Working queue navigation and live counts | Pass |
| C-1204 amount discrepancy displayed | Pass |
| Amount warning remains on decision page | Pass |
| C-1210 approval blocked while incomplete | Pass |
| C-1204 supervisor escalation | Pass |
| C-1201 direct approval | Pass |
| Exact Rs. 1 lakh threshold and required reasons | Pass |
| C-1208 coverage alert and unclear source totals | Pass |
| Refresh resets temporary changes | Pass |
| Mobile layout and browser errors checked | Pass |

```text
17 browser checks passed.
4 rule checks passed.
```

The original claim data was verified to be unchanged.

### Limitations

- All claims and AI answers are fictional examples.
- Approvals and document receipts are simulations.
- No messages are actually sent to customers.
- There is no database, persistent claim history or real supervisor login.
- The application does not perform live AI inference or actual payment processing.
- The source-total comparison supports only clear text patterns and requires manual verification.
- The displayed discrepancy warning does not constitute a production approval gate.
- The required official AI Companion session and submission have not been completed here.

A real version would need authenticated roles, server-side enforcement, source reconciliation, audit history and feedback from actual claims handlers.

---

## Conclusion

This exercise demonstrated the value of understanding how users work before designing software for them. The improved claims desk organizes claims by priority, shows the original documents and retains important warnings until decision time. It also demonstrates status-based approval logic and the difference between a handler's direct approval and supervisor review.

The key lesson is that an AI answer should be treated as a draft, even when its numbers appear consistent. The source evidence and business rules must guide the decision. The practice implementation completed Jobs A–E and the field report, with 17 browser checks and four rule checks passing. Real handler testing and mandatory source verification are needed before any production rollout.
