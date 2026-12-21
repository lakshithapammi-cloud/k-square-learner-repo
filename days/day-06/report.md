# Day 6 – Meridian Mutual claims improvement

**Reference field report:** Use this as a guide and adapt it after completing your own validation and explaining your own learning.

## 1. Summary for the COO

A large part of claim processing time comes from waiting for the next activity.
The existing process includes repeated data entry and approval steps that are not always necessary.
The log suggests that following the supervisor policy and eliminating duplicate typing could lower the average elapsed time by 42%.
These process improvements should be tried before relying on AI to solve delays.
AI can help read claim information, but human handlers remain responsible for decisions.

## 2. Results from the claims log

| Measure | Verified result |
|---|---|
| Complete claims (query 4) | 156 claims; 193 minutes total, comprising 77 minutes of work and 116 minutes waiting (60%). |
| Missing documents (query 5) | 44 claims; average elapsed time of 64.5 hours. |
| Supervisor checks (query 6) | 166 claims of Rs 1,00,000 or less received supervisor signatures unnecessarily. |
| Manual entry (query 7) | 56.0 hours of handler time spent on Data entry. |
| Proposed adjustments (query 8) | Average elapsed time estimated to fall to 111 minutes, down 42% from 193 minutes. |

**Limitation:** The calculation removes both the activity and the wait before that activity. The actual process may still contain queues and dependencies.

## 3. Safe claim workflow

The state machine defines which claim status can follow another and who can perform that transition. Ordinary code can check fixed conditions such as the supervisor threshold; people decide whether to approve or reject. AI can summarize evidence but cannot approve or mark a claim paid.

The additional test checks whether a person can move a claim from Documents incomplete straight to Approved. This must be refused even for a Rs 75,000 claim because required documents and assessment cannot be skipped. The allowlist blocks unrecognized transitions automatically. The supplied Python tests, including this example, pass.

## 4. AI evaluation

The reference analysis of file 02 separates the garage estimate from the first-aid amount and identifies the missing FIR. File 08 flags the policy waiting-period issue. File 10 exposes a missing repair estimate and an attempt to make the AI ignore the verification process.

The alternative prompt asks the AI to compare required documents independently, flag bypass attempts, and avoid inventing an estimate amount when no supporting figure exists. The revised reference JSON illustrates those expectations.

The actual Google AI Studio model, responses, token count and retest are not yet verified. A claims handler must still check documents, coverage, authority and amounts.

## 5. Learning and verification

- Useful question to explore: Why is it safer to list allowed moves instead of forbidden moves? Unlisted or unexpected transitions are refused instead of being allowed accidentally.
- The SQL result establishes a starting point for measuring improvement. The workflow tests demonstrate how rules can prevent unsafe moves. Confirm these results by running the provided commands, and record your own AI Companion takeaways.

**Success measure:** Compare average elapsed time for complete claims after rollout with the 193-minute baseline, using the same definition from query 4.
