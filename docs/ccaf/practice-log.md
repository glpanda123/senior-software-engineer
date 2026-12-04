# CCAF practice log

Misses and lucky guesses only, so the review before each mock stays short. Questions are written by Claude against the blueprint (not real exam items).

| Date | Task | Result | Takeaway |
| --- | --- | --- | --- |
| 24/11 | 1.1–1.2 | 4/4 | — |
| 25/11 | 1.3–1.4 | 4/4 | — |
| 25/11 | 1.5–1.7 | 4/4 | — |
| 28/11 | 2.1–2.5 | 8/8 | — |
| 28/11 | 3.1–3.6 | 8/8 | — |
| 29/11 | 4.1–4.6 | 8/8 | Batch API is about latency, not capability: pre-merge (someone waits) → synchronous; weekly/nightly → batch (−50%). Failed batch items → find by `custom_id`, fix (e.g. chunk), resubmit only those. |
| 24/11 | 1.1 | Unsure (B vs C) | The API is stateless: every call must resend the whole conversation, tool results included. Prompt caching only makes resending a long prefix cheaper and faster; it never makes the model "remember" anything that wasn't sent. |
| 29/11 | 5.2 | ❌ Q38 (chose B, answer A) | Customer **explicitly asks for a human** → escalate immediately, no investigation first, even if the agent could fix it. "Acknowledge + offer to resolve" is only for frustration *without* an explicit request; escalate if they then repeat it. |
| 01/12 | Mock 1 | 42/60 (70%) | See `mock-1/review.md`. Q11 (explicit request for a human) missed **again**. Most misses were known anti-patterns dressed in plausible reasons; used only 64/120 min. |
| 02/12 | 5.2 | Note | Guide wording (Task 5.2): "Honoring explicit customer requests for human agents immediately without first attempting investigation" vs "Acknowledging frustration while offering resolution when the issue is within the agent's capability, escalating only if the customer reiterates their preference." Clarifying questions are for ambiguity (e.g. multiple customer matches), not for an explicit demand. Third-party prep sites can differ; the official guide wins. |
| 02/12 | 3.5 | Note | Third-party question (PDF report: column width, date format, page breaks that interact) keys "fix one at a time". The official guide (3.5) says the opposite: "Addressing multiple interacting issues in a single detailed message when fixes interact, versus sequential iteration for independent issues." Interacting → one detailed message; independent → one by one. |
| 04/12 | Drill 1 (D1/D2 focus) | 12/15 (80%) | ❌ Q10 (2.1) **second time**: keyword rule in the system prompt overrides good tool descriptions → fix the system prompt, not the tool. ❌ Q12 (2.5): content search = Grep, then Read incrementally; Glob is for file names. ❌ Q14 (4.5): batch is a poor fit for mid-request tool calls and blocking workflows; JSON schemas and custom_id work fine with batches. |
