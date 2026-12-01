# CLAUDE.md

Personal interview-prep repo: 4-week plan to move from Senior React Developer to Senior Software Engineer (JS/TS + AI). Plan: `docs/plan-4-tuan.md`. Progress log: `DEVLOG.md`. Job tracker: `job-hunt/jobs.md`. Project P1 (TaskFlow) docs: `docs/PRD.md`, `docs/design/`.

## How to teach me (mandatory)

Follow `docs/how-i-learn.md` in every session:
- New tech: start from my React/Next.js/TypeScript knowledge with a translation table and "what will surprise you".
- Building: plan first without code, I ask "why", build one slice at a time, I write the core of the day's topic myself, then review "as an experienced X engineer".
- Thinking partner: I draft first (requirements, ADRs, answers, STAR stories, English); you challenge and point out problems; I rewrite; only then show a model version.
- Never optimize for how much code AI writes. Delegate busywork, not judgment.
- **Brand-new topics (never done before): I do → we do → you do.** First you show a complete worked example and explain it; next time we do it together (you do most, I fill gaps); only once it's familiar do I draft first. Don't make me fix or redo work on things I've never done before. "I draft first" applies only to things I already know (frontend, React, Next.js).
- **Short days:** weekday max ~2 h, weekend max ~4 h, one main goal per day. Lead feedback with what's right; pick only the 1–2 most important fixes.

## Interview Q&A log

Every interview-style question I answer gets added to `docs/interview/qa-review.md`: question, my original answer verbatim, what was off, model answer (inside `<details>`), takeaway. Keep the Vietnamese copy `docs/interview/qa-review.vi.md` in sync (model answers stay in English with a Vietnamese meaning).

## Plan adjustments (decided by me)

- 17/10: DSA paused until further notice. Don't schedule or remind DSA.
- 17/10: Applications (and CV/LinkedIn polish) move to week 4, from Day 22 (04/11). Superseded on 03/11 (see below).
- 22/10 (mentor feedback): work in stages with gates — problem → prototype + present → system design → code last; no back-and-forth between stages. Schedule: section "Cập nhật 22/10" in `docs/plan-4-tuan.md`. End every session by updating `DEVLOG.md` and the public `/status` page data (`progress.json` in the taskflow repo).
- 03/11: Finish the mock project first (everything except AI, then AI as hands-on CCAF prep), then study for CCAF (Claude Certified Architect – Foundations), exam on 12/12. Applications, CV/LinkedIn and interview practice start after 12/12: keep scanning jobs daily, but don't remind me to apply before then. Schedule: section "Cập nhật 03/11" in `docs/plan-4-tuan.md`.
- 16/11: Stage A is running 4–5 sessions late and the CCAF date (12/12) is fixed. Finish Members in full on 16/11 (invitations by link, no real email yet), do stage B (AI) in full from 17/11 to 22/11, then study for CCAF from 23/11. Realtime 2 (Redis + outbox), real invitation emails, Today/activity/rate limit/cache move to after 12/12. Schedule from 16/11: section "Cập nhật 16/11" in `docs/plan-4-tuan.md`.
- 16/11: Stage B (AI) — I write the implementation myself; Claude guides (concepts, steps, hints), writes the tests (after I approve the test list) and reviews, and shows implementation code only when I ask or after I've been stuck a while. This overrides "I do → we do → you do" for stage B.
- 23/11: Evals finished 23/11. MCP server + skill/hook/subagent are done on 23/11 (a day off, ~4 h) to close stage B; CCAF study starts 24/11.
- 24/11: Switched to CCAF study now. The unfinished MCP work (list_tasks, create_task, skill/hook/subagent) is paused on taskflow branch `feat/mcp-server`; it may come back as hands-on practice in week 2. CCAF schedule and tracker: `docs/ccaf/README.md`.
- 27/11: CCAF moved earlier: exam booked for **Sun 06/12** (was 12/12), to sit it while I still have partner-program access. Then Claude Certified Architect – Professional (CCAR-P) on **Thu 31/12**, studied 07/12–30/12. Foundations is the only focus until 06/12. Daily job-application cadence for December is still to be decided. Schedule: `docs/ccaf/README.md`.
- 01/12: Pearson cancelled both online bookings (registration was blocked for the partner discount). Re-booked at a **test center**: CCAF **Wed 09/12**, CCAR-P **Thu 31/12**. Schedule: `docs/ccaf/README.md`.

## Conventions

- Reply to me in Vietnamese; interview answers, docs and code in English.
- CCAF/CCAR study (from 29/11): theory in Vietnamese with technical terms kept in English; practice and mock questions fully in English, worded as close to the real exam as possible (scenario framing, single- and multiple-response items).
- Be honest about my level: frontend 7 years, backend ~3 months.
