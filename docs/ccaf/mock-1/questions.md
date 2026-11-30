# CCAF mock exam 1

Written by Claude against the official blueprint (v1.1); not real exam items. Interactive version: https://claude.ai/artifact/KbarAC9Kch9hWkvkPTTMU9

60 items · 4 scenarios · 120 minutes. The answer key is in `key.b64` (base64, to avoid spoilers).

## Scenario: Customer Support Resolution Agent

*You are building a customer support resolution agent using the Claude Agent SDK. The agent handles high-ambiguity requests like returns, billing disputes, and account issues. It has access to your backend systems through custom Model Context Protocol (MCP) tools (get_customer, lookup_order, process_refund, escalate_to_human). Your target is 80%+ first-contact resolution while knowing when to escalate.*

**Question 1.** Your agent occasionally ends a turn with "Let me look up that order for you" and never calls lookup_order. The loop implementation exits as soon as the first content block in a response is a text block. What is the most reliable fix?

A. Exit the loop only when the response contains no text blocks at all, treating any text as a sign that the model still intends to continue.
B. Base loop control on stop_reason: execute the requested tools and continue while it is "tool_use", and stop only when it is "end_turn".
C. Cap the loop at five iterations as the primary stopping mechanism, and return the last text block produced when the cap is reached.
D. Add a system-prompt rule that the model must call any needed tools before writing text to the customer, so that text never appears alongside a tool request.

**Question 2.** Company policy requires human approval for any refund above $500. The rule is stated clearly in the system prompt, yet audit logs show that about 2% of refunds above $500 were processed automatically, usually after customers pushed back persuasively. What is the most effective fix?

A. Add few-shot examples showing the agent politely declining large refunds and escalating even when customers push back persuasively.
B. Have the agent output a self-assessed confidence score before each refund, and automatically block any refund scored below 0.9.
C. Add a tool-call interception hook that blocks process_refund calls above $500 and redirects those cases to escalate_to_human.
D. Restate the $500 rule at the end of the system prompt as well as the beginning, since repetition and recency both improve adherence to critical instructions.

**Question 3.** Human agents who receive escalations do not have access to the conversation transcript. They report that they often have to ask customers to repeat information the AI agent already collected. What should escalate_to_human send?

A. A structured summary with the verified customer ID, the issue, root-cause findings, actions already taken, amounts, and a recommended next step.
B. A free-text narrative written by the agent describing how the conversation went, including the customer's tone and each question asked.
C. A message asking the customer to summarize their issue again when the human agent joins, so that the human hears it in the customer's own words.
D. Only the verified customer ID, so that the human agent can look up the account, orders, and refund history directly in the backend systems.

**Question 4.** A customer writes: "I was charged twice for order #A-1180, order #A-1203 arrived damaged, and I need to update my shipping address." The agent resolves the duplicate charge and ends the conversation without addressing the other two issues. Which approach fixes this?

A. Update the greeting to ask customers to send one issue per message, so that the agent can resolve each request in its own focused conversation.
B. Decompose the message into separate concerns, investigate each one using the shared customer context, and reply once with a resolution for all of them.
C. Increase max_tokens so that the agent has enough room to write a response that covers every issue the customer raises.
D. Escalate any message that contains more than one issue to a human agent, since multi-issue requests are more complex than the agent is designed for.

**Question 5.** lookup_order returns order dates as Unix timestamps, while the shipping MCP server returns ISO 8601 strings and the returns system uses "DD/MM/YYYY". The agent regularly miscalculates whether an order is within the 30-day return window. What is the most reliable fix?

A. Add a PostToolUse hook that converts every date in tool results to ISO 8601 before the model processes it.
B. Ask the three backend teams to standardize on one date format in their next release.
C. Add a section to the system prompt explaining how to interpret each of the three date formats and how to compute the return window from each.
D. Add a calculate_days_since tool and instruct the agent to call it for every date comparison it makes.

**Question 6.** A teammate proposes replacing the agent's model-driven tool selection with a fixed sequence for every request: get_customer, then lookup_order, then process_refund. What is the best response?

A. Adopt the fixed sequence for every request, because deterministic workflows are always more reliable than model decisions.
B. Keep model-driven tool selection, and enforce only the ordering that must always hold (a verified customer before any refund) in code.
C. Keep the current design unchanged, and add more few-shot examples of correct tool sequences so that the model learns the preferred order for each request type.
D. Let the model choose tools freely, but cap every conversation at three tool calls so that it cannot wander through unnecessary lookups.

**Question 7.** The agent has two tools: search_orders ("Searches orders") and lookup_order ("Gets an order"). When customers give an exact order ID, the agent often calls search_orders, which returns dozens of fuzzy matches. What is the most effective first step?

A. Remove search_orders entirely, so that the agent can only look up orders by exact ID and must ask customers for one when they do not provide it.
B. Rewrite both descriptions to state each tool's expected inputs, example queries, edge cases, and when to use it instead of the other.
C. Add a routing layer that detects order-ID patterns in each customer message and pre-selects lookup_order before the model is called.
D. Add ten few-shot examples of order-ID queries to the system prompt, each showing the agent calling lookup_order rather than search_orders.

**Question 8.** process_refund can fail for three reasons: a payment-gateway timeout, an order outside the 30-day refund window, and missing permissions for corporate accounts. It currently returns {"isError": true, "message": "Refund failed"} in every case, and the agent retries all failures before telling customers there is "a system issue". What should change?

A. Put the raw HTTP status code and the gateway's error body into the message field, so that the agent has the full technical details of each failure.
B. Return structured errors with an errorCategory (transient, business, or permission), an isRetryable flag, and a customer-friendly explanation.
C. Remove the isError flag and return failures as ordinary results, so that the agent continues the conversation instead of stopping on errors.
D. Retry every failed refund up to three times with exponential backoff before informing the customer, since most refund failures are temporary.

**Question 9.** lookup_order returns an empty list both when an order does not exist and when the order database times out. During a recent database incident, the agent told hundreds of customers that their orders could not be found. What is the best fix?

A. Increase the database query timeout substantially, so that lookups complete even when the database is under heavy load.
B. Return an empty result only for a successful query with no matches, and return a retryable transient error when the lookup could not run.
C. Add an instruction to the system prompt: "If lookup_order returns no results, the system may be down; ask the customer to try again later."
D. Treat every empty result as an error, so that the agent always retries the lookup before telling a customer that an order cannot be found.

**Question 10.** Over time the support agent has been given 18 tools covering inventory, marketing analytics, HR, and support. Tool-selection errors have risen steadily. What is the most effective change?

A. Merge all 18 tools into a single execute_action tool with an action parameter, so that the model never has to choose between tools.
B. Keep all 18 tools available, and add a paragraph to the system prompt describing what each tool does and when the agent should use it.
C. Limit the agent to the four or five tools its support role needs, and handle rare cross-domain needs with narrowly scoped tools.
D. Set tool_choice to "any", so that the agent always calls one of the 18 tools instead of answering from its own knowledge.

**Question 11.** A customer writes: "This is the third time I'm contacting you about this charge. Transfer me to a person." The billing dispute is one the agent could normally resolve on its own. What should the agent do?

A. Escalate to a human agent immediately, without investigating first, and pass a structured handoff summary.
B. Acknowledge the frustration and offer to resolve the dispute first, escalating only if the customer asks again.
C. Investigate the billing record fully first, so that the human agent receives complete context, and then escalate.
D. Run sentiment analysis on the message and escalate only if the negativity score exceeds the threshold.

**Question 12.** A customer asks the agent to match a competitor's lower price. Your policy covers price adjustments only when your own site's price drops within 14 days of purchase, and says nothing about competitor prices. What should the agent do?

A. Ask for a screenshot of the competitor's price and approve the adjustment if the difference is under 10%.
B. Apply the own-site price adjustment rule, since competitor matching is a similar situation.
C. Decline the request, since anything the policy does not explicitly allow is forbidden.
D. Escalate to a human agent, because the policy does not address competitor price matching at all.

**Question 13.** First-contact resolution is 55%, well below the 80% target. Logs show the agent escalating straightforward damaged-item replacements that include photo evidence, while trying to handle policy-exception requests on its own. Which TWO changes most directly improve escalation calibration? (Select TWO.)

A. Add explicit escalation criteria to the system prompt, such as policy exceptions or gaps, explicit requests for a human, and inability to make progress.
B. Add few-shot examples showing straightforward cases resolved autonomously and policy-exception cases escalated, with the reasoning for each.
C. Escalate automatically whenever sentiment analysis detects customer frustration.
D. Route a request to a human whenever the agent's self-reported confidence is below 7 out of 10.
E. Train a separate classifier on historical tickets to decide which requests to escalate.

**Question 14.** In sessions involving several orders, the agent hits its context budget after about six order lookups. Each lookup_order result contains about 45 fields, of which the agent uses around six (status, items, amounts, dates). What is the most effective fix?

A. Instruct the agent to call lookup_order less often, and to reuse results from earlier lookups wherever possible.
B. Summarize the full conversation history every three turns, so that older tool results are compressed before the budget is reached.
C. Switch to a model with a larger context window, so that sessions with many order lookups fit without summarization.
D. Trim each lookup_order result to the fields relevant to support decisions before it enters the conversation context.

**Question 15.** Forty minutes into a long session, a customer agreed to accept $85 in store credit instead of a refund. After the conversation history is summarized to save context, the agent processes an $85 refund instead. What is the best fix?

A. Instruct the summarizer to preserve all important agreements and amounts when it condenses the conversation history.
B. Disable history summarization for all sessions, so that no detail from earlier in the conversation is ever lost.
C. Have the agent ask the customer to reconfirm all previous agreements before it takes any action on their account.
D. Keep a case-facts block of order IDs, amounts, and agreed resolutions in every request, outside the summarized history.

## Scenario: Code Generation with Claude Code

*You are using Claude Code to accelerate software development. Your team uses it for code generation, refactoring, debugging, and documentation. You need to integrate it into your development workflow with custom slash commands, CLAUDE.md configurations, and understand when to use plan mode vs direct execution.*

**Question 16.** A new team member reports that Claude Code ignores the team convention "use pnpm, never npm". A senior developer's sessions follow it consistently. The repository's root CLAUDE.md does not mention package managers. What is the best fix?

A. Add the convention to the project-level CLAUDE.md that is committed to the repository.
B. Ask the new team member to copy the senior developer's ~/.claude/CLAUDE.md onto their machine.
C. Create a skill in .claude/skills/ that explains the package-manager convention.
D. Ask the new team member to run /compact at the start of each session.

**Question 17.** Your root CLAUDE.md has grown to 900 lines covering testing, API conventions, deployment, and frontend styling. Maintainers struggle to keep it current, and Claude applies frontend guidance while editing backend code. What is the best restructuring?

A. Move the entire file to ~/.claude/CLAUDE.md, so that each developer can edit it without going through code review.
B. Convert every section into a slash command, so that developers load each set of conventions only when they remember to run it.
C. Split it into topic files in .claude/rules/ (testing.md, api-conventions.md, deployment.md), each scoped to the paths it applies to.
D. Remove older and less-used sections until the file is under 450 lines, so that Claude can give the remaining guidance more attention.

**Question 18.** Claude follows the conventions in packages/billing/CLAUDE.md in some sessions but not others. You suspect the file is not always being loaded. What should you do first?

A. Rewrite the conventions in capital letters so that they stand out.
B. Copy the contents of packages/billing/CLAUDE.md into the root CLAUDE.md.
C. Restart Claude Code and check whether the behavior changes.
D. Run /memory to see which memory files are loaded in the session.

**Question 19.** Your team wants a /release-notes command available to every developer. One developer also wants a personal variant with a different output format, without affecting teammates. Which TWO actions achieve this? (Select TWO.)

A. Put the personal variant in ~/.claude/commands/ under a different name.
B. Put both commands in .claude/commands/ and add an owner field to each.
C. Edit the team command in .claude/commands/ locally and avoid committing the change.
D. Ask each developer to add the team command to ~/.claude/commands/ during onboarding.
E. Put the team command in .claude/commands/ and commit it to the repository.

**Question 20.** Your /deps-audit skill analyzes the whole dependency tree and prints thousands of lines of output. After running it, developers notice that Claude loses track of the task they were working on. What is the best fix?

A. Move the skill's instructions into CLAUDE.md so that they are loaded at the start of every session.
B. Add context: fork to the skill's frontmatter so that it runs in an isolated context and returns only a result.
C. Add allowed-tools to the frontmatter to limit the skill to read-only tools, so that it cannot change the session state.
D. Add argument-hint to the frontmatter so that developers narrow the audit to a single package.

**Question 21.** A /scaffold-component skill should only create new files. It must never run shell commands or modify existing files. How should you enforce this?

A. Add a PostToolUse hook that logs every Bash command the skill runs, for later review.
B. Add context: fork, so that anything the skill does stays isolated from the main session.
C. Set allowed-tools in the skill's frontmatter to only the file-creation tools the skill needs.
D. State clearly at the top of the SKILL.md body that the skill must never run shell commands or edit existing files.

**Question 22.** Developers often invoke your /fix-issue skill without an issue number, and Claude then guesses which issue they mean. What is the simplest fix?

A. Add context: fork so that a wrong guess does not affect the main session.
B. Restrict the skill with allowed-tools so that it cannot act without an issue number.
C. Add argument-hint to the skill's frontmatter to prompt for the issue number.
D. Add a list of all open issues to CLAUDE.md so that Claude can match the right one.

**Question 23.** Terraform conventions must apply whenever Claude edits a .tf file. Your .tf files live under infra/, under modules/, and inside several service directories. What is the best way to load these conventions?

A. Create a /terraform skill and ask developers to invoke it before editing .tf files.
B. Add the Terraform conventions to the root CLAUDE.md.
C. Create .claude/rules/terraform.md with paths: ["**/*.tf"] in its YAML frontmatter.
D. Add a CLAUDE.md file to the infra/ directory containing the Terraform conventions.

**Question 24.** A production error has a clear stack trace pointing to a null check missing in a single function. How should you use Claude Code?

A. Delegate the investigation to the Explore subagent to protect the main context.
B. Write a short architecture decision record before changing the function.
C. Start in plan mode to explore the surrounding code before making any change.
D. Use direct execution, since the change is small and its scope is clear.

**Question 25.** You need to replace your HTTP client library in about 50 files. There are two viable approaches: introduce an adapter layer, or migrate each call site directly. What is the best way to use Claude Code?

A. Use plan mode to explore call sites and choose an approach, then implement it with direct execution.
B. Use direct execution file by file, fixing compilation and test errors as they appear, since each call site change is simple.
C. Describe both approaches in CLAUDE.md, and let Claude decide which to apply as it edits each file.
D. Use fork_session to implement both approaches fully in parallel, and keep whichever one compiles first.

**Question 26.** You need to add a caching layer to a service in a domain you are unfamiliar with, and you are unsure about invalidation and failure behavior. What should you do before implementation starts?

A. Provide ten concrete input/output examples showing which responses should be cached and for how long.
B. Ask Claude to implement a first version immediately, then iterate on whatever bugs and edge cases appear in testing.
C. Enable plan mode, and let Claude research and choose the caching strategy on its own before writing code.
D. Have Claude interview you about invalidation, failure modes, and consistency before it writes any code.

**Question 27.** Claude's changes introduced three problems: the data model change broke validation, which in turn broke serialization of API responses. Fixing any one of them affects the others. How should you ask for fixes?

A. Describe all three problems, and how they affect each other, in a single detailed message.
B. Ask for one fix per message, starting with whichever problem is easiest, so that each change can be verified in isolation.
C. Open three separate sessions so that each problem is fixed in parallel by an independent instance.
D. Revert all changes and ask Claude to implement the feature again from scratch with more care.

**Question 28.** Your team wants Claude Code to read and update Jira tickets. The integration needs an API token, and every developer should get the same setup. What is the best approach?

A. Configure an existing community Jira MCP server in the project .mcp.json, with the token as ${JIRA_TOKEN}.
B. Build a custom Jira MCP server in-house, so that the team controls every tool and its descriptions.
C. Ask each developer to configure the Jira server in their own ~/.claude.json with their own token.
D. Commit the API token directly in .mcp.json, so that every developer gets a working setup automatically.

**Question 29.** You need to find every caller of formatCurrency. The function is re-exported from utils/index.ts, both under its own name and under the alias fmtMoney. What is the most reliable approach?

A. Read every file under src/ up front to build a complete call graph before searching.
B. Use Glob with a pattern such as **/*currency* to find the files that are likely to call it.
C. List every name utils/index.ts exports for the function, then Grep for each name across the codebase.
D. Grep for "formatCurrency" across the whole codebase, including test files.

**Question 30.** Yesterday you ran a long investigation session on the payments module. Overnight, a large rebase changed most of the files you analyzed. You want to continue the investigation today. What is the best approach?

A. Use fork_session to branch from yesterday's session, so that the original analysis is preserved.
B. Resume yesterday's session and ask Claude to re-read every file it analyzed before answering.
C. Resume yesterday's named session with --resume and continue the investigation as normal.
D. Start a new session and seed it with a structured summary of yesterday's key findings.

## Scenario: Multi-Agent Research System

*You are building a multi-agent research system using the Claude Agent SDK. A coordinator agent delegates to specialized subagents: one searches the web, one analyzes documents, one synthesizes findings, and one generates reports. The system researches topics and produces comprehensive, cited reports.*

**Question 31.** The coordinator runs all four subagents for every query, including simple factual questions such as "What year was the company founded?". Simple answers take minutes and cost far more than necessary. What is the best fix?

A. Have the coordinator assess each query's complexity and invoke only the subagents that it actually needs.
B. Cache the full pipeline's output for each query so that repeated questions are answered instantly.
C. Reduce the system to two subagents, so that every query runs through a shorter pipeline.
D. Add a keyword-based router in front of the coordinator that sends short questions straight to the report generator.

**Question 32.** A report on "the impact of remote work on cities" covers only housing prices. Logs show the coordinator assigned three subtasks: "remote work and housing prices", "remote work and rent trends", and "remote work and real estate demand". Each subagent completed its subtask well. What should you change?

A. Improve the search subagent's query-generation prompt so that it explores more angles per subtask.
B. Instruct the synthesis subagent to broaden coverage beyond the findings it receives, using general knowledge.
C. Change the coordinator's decomposition to split the topic into distinct subtopics such as transport, retail, and tax base.
D. Increase the number of results the search subagent returns for each assigned subtask.

**Question 33.** After a configuration refactor, the coordinator stopped delegating: it now performs all research itself. There are no errors in the logs, and the subagent definitions are unchanged. What is the most likely cause?

A. The coordinator's model was changed to one that does not support delegation.
B. The subagents lost their web search tools during the refactor.
C. The coordinator's allowedTools configuration no longer includes "Task".
D. The subagent descriptions became too long for the coordinator to read.

**Question 34.** Web search and document analysis are independent, but the coordinator calls the search subagent, waits for it, and only then calls the analysis subagent. What change reduces latency most?

A. Reduce the number of documents the analysis subagent processes per query.
B. Have the coordinator emit both Task calls together in a single response.
C. Switch both subagents to a faster, smaller model, so that each step finishes sooner.
D. Merge the two subagents into one that searches and analyzes, removing a round trip.

**Question 35.** The synthesis subagent's reports repeat generic claims and lack citations. Its prompt from the coordinator reads: "Synthesize the research findings on <topic>." Which TWO changes address this? (Select TWO.)

A. Configure the synthesis subagent to inherit the coordinator's conversation history.
B. Increase max_tokens for the synthesis subagent.
C. Give the synthesis subagent web search tools so that it can find its own sources.
D. Include the complete findings from the search and analysis subagents directly in the synthesis subagent's prompt.
E. Pass findings as structured records that separate content from metadata, such as claim, excerpt, source URL, and publication date.

**Question 36.** After synthesis, the coordinator notices that the draft report has no findings on regulatory changes, which the user specifically asked about. What should happen next?

A. The entire pipeline reruns from scratch with the original query, in case the first run was unlucky.
B. The report is delivered as is, with a note explaining that regulatory changes were not covered.
C. The coordinator sends targeted regulatory queries to the search and analysis subagents, then re-runs synthesis with the new findings.
D. The synthesis subagent fills the gap from the model's general knowledge, clearly labeled as background information.

**Question 37.** The coordinator's system prompt is a 40-step procedure that tells each subagent exactly which queries to run and in what order. Subagents perform poorly on topics that do not fit the procedure. What is the best change?

A. Replace the procedure with research goals and quality criteria, such as coverage, source diversity, and citation requirements.
B. Split the procedure across 40 single-purpose subagents, each owning one step.
C. Add more steps and branches to the procedure to cover the topics that currently fail.
D. Add a few-shot example for each of the 40 steps, so that subagents see exactly what is expected.

**Question 38.** To reduce latency, a teammate proposes letting the search subagent send its results directly to the synthesis subagent, bypassing the coordinator. What is the strongest argument against this?

A. The synthesis subagent can only accept input produced by the coordinator's model, so search results would be rejected.
B. Direct communication between subagents always uses more tokens than routing the same information through the coordinator.
C. Subagents in the Agent SDK cannot technically exchange messages with each other, so the change cannot be implemented.
D. The coordinator is the single point for observability, consistent error handling, and control over what each subagent receives.

**Question 39.** A user asks: "Why did customer churn increase last quarter?" Nobody knows in advance which data sources or factors will matter. Which decomposition strategy fits best?

A. A fixed five-step prompt chain that runs the same analyses, in the same order, for every churn question.
B. Map the available data first, focus on the highest-impact areas, and adapt the plan as findings emerge.
C. Running every subagent in parallel with the same original question, then merging their answers.
D. A single large prompt containing all available data, asking the model to answer in one pass.

**Question 40.** The document analysis subagent has a generic fetch_url tool. It frequently fetches unrelated web pages instead of analyzing the documents it was assigned. What is the best fix?

A. Add an instruction to the subagent's system prompt to fetch only the documents it has been assigned.
B. Give the subagent a second tool for fetching assigned documents, keeping fetch_url for flexibility.
C. Have the coordinator review and approve every URL before the subagent is allowed to fetch it.
D. Replace fetch_url with a load_document tool that accepts only validated document URLs as input.

**Question 41.** The research agent has two tools, analyze_content (for web pages) and analyze_document (for PDFs), with nearly identical descriptions. The agent frequently routes web results to analyze_document. What is the best fix?

A. Merge both tools into a single analyze tool that accepts any content type and decides internally.
B. Add a router that inspects each input's type before the model is asked to choose a tool.
C. Add few-shot examples to the system prompt showing which tool to use for each input type.
D. Rename analyze_content to extract_web_results and give it a web-specific description.

**Question 42.** The coordinator's system prompt contains: "Whenever the user mentions a report, use generate_report." Users who ask "find existing reports on battery recycling" trigger report generation instead of a search, even though both tools are well described. What should you do?

A. Rewrite the keyword-triggered instruction in the coordinator's system prompt.
B. Expand generate_report's description to explain in detail when it should not be used.
C. Remove generate_report from the agent and produce reports in a separate pipeline.
D. Add more example queries about existing reports to the search tool's description.

**Question 43.** Agents repeatedly call list_documents with different filters just to discover what exists in your internal knowledge base before deciding what to read. What is the best improvement?

A. Expose the knowledge base catalog (titles, sections, dates) as an MCP resource.
B. Increase list_documents' page size so that each exploratory call returns more results.
C. Add a separate list_documents tool for each category, so that agents can browse by area.
D. Paste the full catalog into every agent's system prompt and refresh it each week.

**Question 44.** The document analysis subagent fails on 2 of 10 assigned documents because the PDFs are corrupted. Currently, any subagent failure aborts the entire research workflow. What is the best design?

A. Have the subagent skip the corrupted documents and report success, so that the workflow is not interrupted.
B. Return results for the 8 documents plus structured errors for the 2 failures, and let the coordinator proceed and note the gap.
C. Keep aborting the whole workflow on any failure, since a report built on partial results could mislead readers.
D. Have the subagent keep retrying the corrupted documents with backoff until each one succeeds.

**Question 45.** Two credible sources report the national unemployment rate as 4.1% (published March 2025) and 5.3% (published October 2026). The synthesis states: "Sources disagree on the unemployment rate." What is the best fix?

A. Drop both figures and report that the rate is uncertain, since credible sources disagree.
B. Keep only the more recent figure and discard the older one, since newer data is always more reliable.
C. Average the two values and report 4.7%, citing both sources as support for the combined figure.
D. Require a publication or collection date with each statistic, so the synthesis can present the figures as change over time.

## Scenario: Structured Data Extraction

*You are building a structured data extraction system using Claude. The system extracts information from unstructured documents, validates the output using JSON Schemas, and maintains high accuracy. It must handle edge cases gracefully and integrate with downstream systems.*

**Question 46.** Your pipeline asks Claude to "respond only with valid JSON". About 3% of responses fail to parse, usually because of trailing text or a missing bracket. What is the most reliable fix?

A. Add a stronger instruction to the prompt not to include any text outside the JSON object.
B. Add a post-processor that repairs common JSON errors, such as trailing text and missing brackets.
C. Retry any response that fails to parse, up to three times, before marking the document as failed.
D. Define an extraction tool with your JSON Schema as its input schema, and read the tool_use input.

**Question 47.** The schema has a required contract_end_date field. For open-ended contracts, which have no end date, the model returns plausible but invented dates. What is the best fix?

A. Make contract_end_date nullable and tell the model to return null when no end date is stated.
B. Add validation that every contract_end_date falls after the contract's start date.
C. Add a clear instruction to the extraction prompt never to invent dates that are not in the document.
D. Remove contract_end_date from the schema and compute it downstream from the contract term.

**Question 48.** The document_type field is an enum with the values invoice, receipt, and purchase_order. New document types such as credit notes are being forced into "invoice", which corrupts downstream reporting. What is the best schema change?

A. Replace the enum with a free-text string field so that the model can describe any type.
B. Add credit_note to the enum, and add further values whenever a new type appears.
C. Remove document_type from the schema and infer it downstream from other fields.
D. Add an "other" enum value plus a document_type_detail string describing the type.

**Question 49.** You have three extraction tools (extract_invoice, extract_contract, and extract_receipt), and the document type is not known in advance. Sometimes the model replies in plain text ("This appears to be an invoice") instead of calling a tool. How should you configure tool_choice?

A. Merge the three tools into one extraction tool with every field optional.
B. Keep tool_choice at "auto" and instruct the model to always call a tool.
C. Set tool_choice to "any" so that the model must call one of the tools.
D. Force extract_invoice, since invoices are the most common document type.

**Question 50.** Schema validation passes, but in about 4% of invoices the line items do not add up to the stated total. Which TWO changes best improve accuracy? (Select TWO.)

A. Extract both stated_total and calculated_total, and flag any extraction where they differ.
B. When a discrepancy is found, send a follow-up request that includes the original document, the failed extraction, and the specific discrepancy, so the model can correct itself.
C. Tighten the schema with minimum and maximum values on every amount field.
D. Switch from tool use to text-mode JSON, which handles arithmetic better.
E. Add "double-check your arithmetic" to the extraction prompt.

**Question 51.** You are designing a retry policy for failed validations. For which TWO failure types is a retry with error feedback likely to succeed? (Select TWO.)

A. A date was extracted as "03/04/2026" instead of the required ISO 8601 format.
B. The scanned document's tax ID section is illegible.
C. The delivery terms are only in a separate purchase order that was not sent with the request.
D. The document does not contain a tax ID at all.
E. A value was placed in the wrong field, such as the vendor's address in billing_address.

**Question 52.** Product specification sheets describe dimensions informally ("approx. 2 ft", "half a metre", "30cm-ish"). The model often returns null for the required dimension fields or converts units inconsistently. Detailed instructions have not helped. What is the most effective next step?

A. Write longer instructions that list every unit conversion and rounding rule the model should apply.
B. Make the dimension fields optional, so that documents with informal measurements still pass validation.
C. Add few-shot examples of correct extraction from varied informal measurement formats.
D. Switch to a larger model, which is better at interpreting informal language.

**Question 53.** Classifying documents as "amendment" or "new contract" is inconsistent for borderline cases, such as amendments that restate the entire agreement. Which few-shot strategy is most effective?

A. Provide examples of every document type in the corpus, including unrelated types.
B. Provide 50 examples of clear-cut amendments and new contracts to cover the space well.
C. Provide one example of each label, without explanations, to keep the prompt short.
D. Provide two to four borderline examples that explain why one label was chosen over the other.

**Question 54.** You run two workloads: (1) a nightly job that processes about 10,000 documents and must finish by 9 a.m., and (2) an instant preview shown to users while they upload a document. Which approach minimizes cost while meeting both requirements?

A. Use the Message Batches API for the nightly job, and the synchronous API for upload previews.
B. Use the Message Batches API for both workloads to capture the 50% saving on all traffic.
C. Use the synchronous API for both workloads, since batch processing has no latency guarantee.
D. Use the synchronous API for the nightly job and the Message Batches API for upload previews.

**Question 55.** Documents arrive continuously, and each must be processed within 30 hours of arrival. Batches can take up to 24 hours to complete. How often should you submit batches?

A. Every 4 hours.
B. Every 30 hours.
C. Once a day at midnight.
D. When 10,000 documents accumulate.

**Question 56.** Your extraction flow calls a lookup_vendor tool partway through each document and then continues extracting based on the result. A teammate wants to move it to the Message Batches API. What is the main issue?

A. The Message Batches API does not support JSON Schemas, so structured output would have to be parsed from free text instead.
B. There is no issue: the Message Batches API executes the tools defined in each request automatically and continues.
C. Batch requests cannot run tools mid-request and continue, so vendor data must be included up front or the flow must stay synchronous.
D. The Message Batches API charges more for requests that include tool definitions, which removes most of the cost saving.

**Question 57.** The first full batch of 50,000 documents had an 18% validation-failure rate, and resubmitting failures proved expensive. What should you do before the next large batch?

A. Relax the validation rules so that fewer documents are reported as failures.
B. Refine the prompt on a representative sample until first-pass success is high, then submit.
C. Move all extraction to the synchronous API so that failures can be retried immediately.
D. Resubmit the entire 50,000-document batch with the same prompt, since failures are often transient.

**Question 58.** On the validation set, overall field accuracy is 97%. After launch, you discover that accuracy on handwritten receipts is only 71%. Which practice would most likely have caught this before you reduced human review?

A. Testing on a larger validation set drawn from the same document mix.
B. Measuring accuracy separately by document type and by field before automating.
C. Asking the model to rate its own accuracy at the end of each batch.
D. Raising the overall accuracy target from 95% to 98% before launch.

**Question 59.** The model outputs a confidence score for each field, and fields below 0.8 go to human review. Audits show that 9% of fields scored above 0.8 are still wrong. What should you do?

A. Raise the review threshold to 0.95, so that only the most confident fields are accepted automatically.
B. Calibrate the threshold on a labeled validation set, and keep stratified sampling of high-confidence extractions.
C. Stop using confidence scores and send every extraction to human review until accuracy improves.
D. Ask the model to recheck each field it scored above 0.8 before the extraction is accepted.

**Question 60.** Your reviewers can check about 300 of the 5,000 documents processed each day. Which documents should be routed to them?

A. The 300 documents with the largest invoice totals, since errors there have the highest financial impact.
B. A uniformly random sample of 300 documents, so that reviewers see an unbiased mix of all document types.
C. Documents with low-confidence fields or ambiguous, contradictory source data, such as those flagged conflict_detected.
D. The 300 most recently uploaded documents, since recent uploads are the most time-sensitive for customers.
