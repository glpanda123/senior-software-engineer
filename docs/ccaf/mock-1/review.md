# Mock 1 review (01/12/2026)

Bilingual review page (EN + VI, every question explained): https://claude.ai/artifact/KZWJ7pwkEwy6Yidqa8NqRE · data: `review-vi.json`

**Score: 42/60 (70%)** · time used 63:46 of 120:00

| Domain | Weight | Right | % |
| --- | --- | --- | --- |
| D1 Agentic architecture | 27% | 10/16 | 63% |
| D2 Tools & MCP | 18% | 6/10 | 60% |
| D3 Claude Code | 20% | 10/12 | 83% |
| D4 Prompts & structured output | 20% | 9/12 | 75% |
| D5 Context & reliability | 15% | 7/10 | 70% |

## Misses

| Q | Task | Chose | Answer | Trap fallen into |
| --- | --- | --- | --- | --- |
| 4 | 1.4 | D | B | Escalate because it is "complex" — multi-issue requests are decomposed, not escalated |
| 6 | 1.1 | A | B | "Deterministic is always better" — keep model-driven selection, enforce only the must-hold ordering in code |
| 11 | 5.2 | B | A | **Second time.** Explicit request for a human → escalate immediately, no investigation, no persuasion |
| 15 | 5.1 | A | D | Prompting the summarizer — facts go in a case-facts block outside the summary |
| 22 | 3.2 | B | C | allowed-tools restricts tools; argument-hint prompts for parameters |
| 26 | 3.5 | C | D | Plan mode ≠ interview pattern; unfamiliar domain → Claude asks *you* questions first |
| 29 | 2.5 | D | C | Grep only the original name misses the alias; list the wrapper's exports first |
| 32 | 1.2 | B | C | Synthesis filling gaps from general knowledge — fix the coordinator's narrow decomposition |
| 35 | 1.3 | AE | DE | Subagents never inherit the coordinator's history; context goes in the prompt |
| 37 | 1.3 | D | A | More few-shot for a rigid procedure — give goals and quality criteria instead |
| 38 | 1.2 | C | D | Invented technical limitation — the real argument is observability, error handling, control |
| 40 | 2.3 | C | D | Human-in-the-loop for every URL — replace the generic tool with a constrained one |
| 41 | 2.1 | B | D | Router — rename/re-describe overlapping tools |
| 42 | 2.1 | B | A | Fixing the tool description — the keyword rule in the system prompt is the cause |
| 44 | 5.3 | A | B | Silent skip reported as success — return partial results + structured errors |
| 51 | 4.4 | CE | AE | Retrying for information absent from the input — retries fix format/structure only |
| 56 | 4.5 | D | C | Invented pricing — batches cannot run tools mid-request |
| 57 | 4.5 | C | B | Switch to sync API — refine the prompt on a sample before the next batch |

## Pattern

Most misses picked an option that sounds reasonable because of its justification clause, while the principle was already known (Q11, Q15, Q35, Q41, Q44, Q51 were all answered correctly in practice). Only 64 of 120 minutes were used: slow down, name the task statement before reading the options, and strike out known anti-patterns first.
