# CCAR-P study (Claude Certified Architect – Professional)

Exam: **Thu 31/12/2026 at a Pearson VUE test center**. Foundations passed on 09/12 (845/1000).
Source: the official Exam Guide **v1.1, effective 7 Dec 2026** (not committed; keep the PDF locally).

## Exam at a glance

| Item | Value |
| --- | --- |
| Items | **70** (60 scored + 10 unscored, not identified). Answer every item. |
| Format | Scenario-based multiple choice; each item states how many responses to select |
| Time | 120 minutes (about 1 min 40 s per item) |
| Pass | Scaled 720 on 100–1,000; score report shows percent correct per domain |
| Assumed knowledge | The whole Foundations scope |
| Validity | 12 months; free online renewal assessment before it lapses |
| Retake | 14 days after a first fail (fee per attempt) |
| Rescheduling | Test center: up to 48 h before the appointment |

What changes from Foundations: questions give you an **artifact** (architecture, config, logs or traces, eval results, ADR, SLA draft, handoff package) and a **stated constraint** (cost ceiling, SLA, residency, reversibility). You pick the option that satisfies the **binding** constraint and name the **trade-off** it forces. Answers claiming "no trade-off needed" are usually wrong (sample 1).

## Domains and objectives

New = never studied for Foundations; Extends = Foundations idea at a higher level.

| # | Domain | Weight | Objectives |
| --- | --- | --- | --- |
| 1 | Solution Design and Architecture | 18% | 1.1 task delegation Claude vs humans (reversibility, stakes, accountability) · 1.2 end-to-end architecture evaluation (what fails first) · 1.3 pattern selection: workflow / agentic / augmented LLM / Skills · 1.4 orchestrator–subagent decomposition (observability, error recovery) · 1.5 value-based decisions under cost/SLA ceilings · 1.6 **deployment surface** (Anthropic API, Bedrock, Vertex AI, Foundry) and **agent runtime** (Messages API loop, Agent SDK / headless Claude Code, Managed Agents) |
| 2 | Models, Prompting, Context Engineering | 13% | 2.1 model tier selection · 2.2 system prompt diagnosis · 2.3 technique selection: zero-shot, few-shot, prompted reasoning vs native thinking, structured output · 2.4 context composition and token economics · 2.5 **cache breakpoints** and Skill packaging (stable before dynamic) · 2.6 reasoning effort and context lifecycle: context editing, memory tool, compaction |
| 3 | Integration | 21% | 3.1 least-privilege tool configuration · 3.2 authn/authz posture (credential exposure, privilege escalation) · 3.3 relieving the binding constraint (retrieval depth, tier, caching, call pattern) · 3.4 instrumentation and monitoring gaps · 3.5 **retrieval architecture**: RAG vs agentic search vs full corpus; contextual retrieval + fallback · 3.6 connection mechanism: MCP vs direct API/CLI vs agent-to-agent · 3.7 progressive discovery vs loading everything · 3.8 reliability controls: rate limits, retry/backoff, **idempotency**, fallback routing |
| 4 | Evaluation, Testing, Optimization | 17% | 4.1 eval coverage gaps (accuracy, groundedness, latency, cost, safety, security) · 4.2 deriving evals from business processes · 4.3 **LLM-as-judge bias**: position, verbosity, self-preference, drift · 4.4 experimental design: trials per case vs run-to-run variance · 4.5 root cause from logs/traces: prompt, retrieval, hallucination, tool/subagent, model mismatch · 4.6 cost and latency optimization (cache hit rate) · 4.7 model version migration: pin, re-tune, re-baseline, defer |
| 5 | Governance, Safety, Risk | 16% | 5.1 guardrail placement · 5.2 **prompt injection** surface: retrieved docs, tool results, MCP responses, third-party Skills · 5.3 risk ranking (attack surface, failure modes, quota exhaustion, supply chain) · 5.4 human-in-the-loop checkpoints by reversibility and stakes · 5.5 compliance controls: residency, retention / ZDR, PII redaction, audit logging, tenant isolation · 5.6 bias source: data vs prompt framing vs eval design |
| 6 | Stakeholder Communication, Lifecycle | 7% | 6.1 unsupportable commitments in requirements/SLAs · 6.2 ADRs that state trade-off and residual risk · 6.3 operational handoff completeness (assumptions, dependencies, runbook) |
| 7 | Developer Productivity, Enablement | 8% | 7.1 packaging Claude Code workflows: plugins, marketplace, managed settings · 7.2 Agent SDK / Claude Code config: permission modes (default, acceptEdits, plan, auto, dontAsk, bypassPermissions), hooks, subagents, headless/CI · 7.3 accountability for AI-generated code |

Familiarity: Extends = 1.3, 1.4, 2.2, 2.3, 3.1, 3.8 (retry), 5.4, 7.2, and D6 (from my own ADR work on TaskFlow). New = 1.6, 2.5, 2.6, 3.5, 4.3, 4.4, 4.7, 5.2, 5.5, 7.1. Because most of D1–D5 is new, the first pass on each new objective is **I watch first**: worked explanation + example question, then practice.

## How the sample questions think

- **Sample 1 (D1):** a residency obligation backed by attestations is the hard constraint → cloud marketplace surface. Accept the trade-offs: feature lag behind the first-party API, and owning the agent loop and session state. ZDR controls *how long* data is held, not *where* it is processed.
- **Sample 2 (D3):** duplicate payments after client-side timeouts on a side-effecting tool → **idempotency key**. Fewer retries or longer timeouts only make the race rarer; a prompt instruction is not enforceable, and the retry happens in the client wrapper where the model sees nothing.
- **Sample 3 (D5):** gate placement follows **reversibility and stakes**. Keep a pre-execution gate only on the irreversible billing charge, constrain the email deterministically, rely on audit for the reversible update. Post-execution review cannot undo a charge; self-reported confidence is not a control.

Recurring rule: prefer the **deterministic, mechanism-level control** that removes the failure, sized to the stated constraint, and state its cost.

## Resources (checked 11/12)

| Source | Blueprint | What it has | How I use it |
| --- | --- | --- | --- |
| Official exam guide v1.1 | **v1.1** (exams from 7/12) | 39 objectives, 3 sample items | The authority. When a site disagrees, the guide wins. |
| certprep.practica.asia/vi/ccar-p | **v1.1** | 39 principles (Kiến thức, by domain, VI/EN), 138 practice items, 12 sample items, 70-item mock, cheatsheet | **Primary.** Read the domain's principles after the lesson, then drill that domain. Full mocks. |
| claudearchitectguide.com/ccar-p | **Old v1.0** (63 items, 38 objectives, D6 = 14%) | 200 items, 63-item mock, drills per domain, flashcards, mistakes deck | **Extra drills only**, D1–D5 and D7. Skip most D6 items (old weight 14% vs 7% now). Its objectives miss several v1.1 topics, and its mock score is not a readiness signal. |

Not covered by the old site (learn from the guide + certprep): deployment surface and agent runtime (1.6), reasoning effort and context lifecycle (2.6), prompt injection surface (5.2), idempotency and reliability controls (3.8), LLM-as-judge bias and trials per case (4.3–4.4), model migration (4.7), plugins and managed settings, permission modes (7.1–7.2).

## Schedule (11/12 → 31/12)

Weekday ~2 h, weekend ~4 h, one main goal per day. Theory in Vietnamese with English terms; practice items in English, exam style.

Each study day: (1) lesson with a worked example in chat, (2) the domain's principles on certprep, (3) certprep drill for those objectives, (4) on weekends, extra drill on claudearchitectguide, (5) every miss goes to the practice log with the control or constraint I overlooked.

| Day | Goal |
| --- | --- |
| Fri 11/12 | Guide walkthrough + **1.6 deployment surface and agent runtime** (sample 1) |
| Sat 12/12 (4 h) | D1 rest: 1.1–1.5 + D1 practice set |
| Sun 13/12 (4 h) | D2: model tiers, prompt diagnosis, techniques, token economics, **prompt caching**, context lifecycle + practice |
| Mon 14/12 | D3 part 1: 3.1 least privilege, 3.2 auth posture, 3.6 connection mechanism, 3.7 progressive discovery |
| Tue 15/12 | D3 part 2: 3.8 reliability controls (idempotency), 3.4 instrumentation, 3.3 binding constraint |
| Wed 16/12 | D3 part 3: 3.5 retrieval architecture + D3 practice set |
| Thu 17/12 | D4 part 1: 4.1 coverage gaps, 4.2 evals from business process, 4.3 LLM-as-judge bias |
| Fri 18/12 | D4 part 2: 4.4 experiment design, 4.5 root cause from traces, 4.6 cost/latency, 4.7 migration + practice |
| Sat 19/12 (4 h) | D5: guardrails, prompt injection, risk ranking, HITL, compliance controls, bias + practice |
| Sun 20/12 (4 h) | D6 + D7 + practice; first pass over all 39 objectives done |
| Mon 21/12 | **Mock 1**: certprep 70-item mock, 120 min, exam conditions |
| Tue 22/12 | Review mock 1 |
| Wed 23/12 – Fri 25/12 | Weakest objectives from mock 1 (one domain per day) |
| Sat 26/12 (4 h) | **Mock 2** + review: claudearchitectguide 63-item mock (fresh questions; score is only indicative) or a mock I write on the v1.1 blueprint |
| Sun 27/12 | Weak areas from mock 2 |
| Mon 28/12 | Mixed drill on artifacts (logs, configs, ADRs, eval results) |
| Tue 29/12 | Cheat sheet pass, light review |
| Wed 30/12 | Rest; check route, ID and arrival time |
| **Thu 31/12** | **CCAR-P exam (test center)** |

## Progress

| Objective set | Studied | Questions right |
| --- | --- | --- |
| D1 1.1–1.6 | | |
| D2 2.1–2.6 | | |
| D3 3.1–3.8 | | |
| D4 4.1–4.7 | | |
| D5 5.1–5.6 | | |
| D6 6.1–6.3 | | |
| D7 7.1–7.3 | | |

## Mock results

| Mock | Date | Score | D1 | D2 | D3 | D4 | D5 | D6 | D7 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
