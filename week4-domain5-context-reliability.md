# Week 4 — Domain 5: Context Management & Reliability (15%)

## d5-01 — Conversation Context in Long Interactions
*Task statement: "5.1 Manage conversation context to preserve critical information across long interactions"*

## Lesson

The Messages API is stateless: nothing carries over between calls unless your application includes it in the next request. In a long-running interaction — a support conversation at turn 40, a research pipeline aggregating many subagent outputs — what survives is entirely determined by how you manage the history you send. Two failure mechanisms dominate the exam.

The first is progressive summarization. Each summarization pass looks reasonable in isolation, but hard facts erode: an exact refund amount becomes "a refund was discussed," an order number and promised date disappear entirely. Numbers, percentages, dates, and customer-stated expectations are precisely the details summaries blur first.

The second is the lost-in-the-middle effect. Models attend reliably to the beginning and end of a long input but process the middle poorly. Tool results make this worse because they accumulate out of proportion to their usefulness — a lookup returning 40 fields when the agent needs 2, repeated several times, buries the facts that matter in the fuzzy middle zone.

The signature fix is a case-facts block: extract durable transactional facts (IDs, amounts, dates, constraints) into a small structured block that lives outside the summarized history and is programmatically injected into every request at an attention-reliable position (the very top or very end — never the middle). The broader hybrid pattern combines three layers: structured extraction of critical data, a summary of general back-and-forth, and recent exchanges kept verbatim. Complement this by trimming verbose tool outputs to relevant fields before they enter history, placing key-findings summaries at the start of aggregated inputs, and requiring upstream agents to return structured data with metadata instead of verbose prose.

Context is also a cost surface. Prompt caching lets you set a `cache_control` breakpoint after a stable prefix (system prompt, few-shot examples); calls reusing that exact prefix within roughly five minutes pay about one tenth of the input price on the cached portion. Cache what repeats; the final user turn changes every call and is not worth caching.

## Key facts

- The API is stateless — the complete conversation history must be passed in each subsequent request, and only what you send exists for the model.
- Progressive summarization condenses numerical values, percentages, dates, and customer-stated expectations into vague summaries; each pass loses precision.
- Lost in the middle: models reliably process the beginning and end of long inputs but may omit information positioned in the middle.
- Tool results accumulate in context and consume tokens disproportionately to their relevance; trim them to relevant fields before they enter history.
- Case-facts block: extract transactional facts into a persistent structured block injected into every prompt, immune to summarization loss and middle-of-context decay.
- Hybrid preservation pattern: structured extraction of critical data + summarized general discussion + recent exchanges retained verbatim.
- Place key-findings summaries at the beginning of aggregated inputs; require subagents to include metadata (dates, source locations) in structured outputs.
- Prompt caching: a `cache_control` breakpoint caches a reusable prefix for ~5 minutes; reuse pays roughly 1/10 of the input price on the cached portion.
- Cache stable sections (system prompt, few-shot examples); do not cache the always-changing final user turn.
- Usable context is smaller than the advertised window: tool definitions and the system prompt consume budget, and attention degrades near the absolute limit.

## Exam traps

- "Summarize the whole conversation" offered as the fix for a forgotten account number or amount — summarization is lossy and silently drops IDs and numbers; the graded answer extracts durable facts into a case block.
- A pure sliding window that keeps only recent turns — it deletes critical facts stated early (the turn-1 allergy, the original order number).
- Assuming a bigger context window solves reliability — attention quality does not scale with window size, and documents near the limit still degrade.
- Options implying the API remembers prior calls — every request must carry its own history.

### Practice Questions — Conversation Context in Long Interactions

### Q d5-01-q01
*Scenario: Customer Support Resolution Agent*

**Stem:**A developer building the support agent notices that at turn 25 the agent no longer knows the order number the customer gave at turn 2, even though the previous API call "went fine." They ask why the API "forgot." What is the accurate explanation?
- A) The API retains conversation state server-side for about five minutes, and this conversation exceeded that retention window
- B) The system prompt persists between calls but user turns do not, so early user-provided details are dropped automatically
- C) The Messages API is stateless, so the application must be sending a truncated history
- D) Conversation state is stored per API key, and a key rotation during the session cleared the stored history

<details><summary>Show answer</summary>

**Answer:** C

**Explanation:** The API is stateless: each request carries its own complete history, so a missing fact means the application stopped sending it. A confuses prompt caching's ~5-minute prefix reuse with server-side memory, which does not exist. B is wrong because nothing persists automatically between calls, not even the system prompt. D invents per-key session storage that the API does not provide.

</details>

### Q d5-01-q02
*Scenario: Customer Support Resolution Agent*

**Stem:**To control token growth, a support agent summarizes older turns every ten exchanges. After three summarization passes, the agent tells a customer "a refund was discussed" but can no longer state the exact refund amount or the promised delivery date. What change best prevents this class of loss?
- A) Extract durable transactional facts into a structured case-facts block kept outside the summarized history and injected into every request
- B) Increase the target length of each summary so that more of the original detail survives every summarization pass
- C) Add an instruction to the summarization prompt telling the model to be extra careful with numbers, then re-summarize from the original transcript
- D) Reduce summarization frequency to every twenty exchanges so fewer lossy passes occur over the conversation's lifetime

<details><summary>Show answer</summary>

**Answer:** A

**Explanation:** A case-facts block keeps hard facts out of the lossy summarization path entirely and pins them at an attention-reliable position. B still passes exact values through repeated lossy compression, only more slowly. C relies on prompt-level care to fix a structural loss mechanism, and precision still erodes across passes. D merely delays the erosion; the numbers and dates still eventually blur.

</details>

### Q d5-01-q03
*Scenario: Multi-Agent Research System*

**Stem:**A coordinator concatenates ten subagents' verbose outputs into one long synthesis prompt. Reviewers notice the final report consistently omits findings from subagents whose output landed in the middle of that prompt, while findings near the start and end are covered well. What is the best structural fix?
- A) Randomize the order of subagent outputs on every synthesis call so no single subagent is systematically disadvantaged
- B) Add an instruction to the synthesis prompt telling the model to give equal weight to every section of the input
- C) Switch to a model with a larger advertised context window so the middle of the input falls under less pressure
- D) Put a key-findings summary at the start of the aggregated input and require trimmed, structured subagent output

<details><summary>Show answer</summary>

**Answer:** D

**Explanation:** Lost-in-the-middle is positional: putting critical findings at an attention-reliable position and shrinking the noise volume addresses the mechanism directly. A just rotates which findings get lost rather than preventing loss. B asks the model to override an attention characteristic that instructions do not reliably fix. C misunderstands the effect — attention quality does not scale with window size, so a bigger window keeps the same middle-zone weakness.

</details>

### Q d5-01-q04
*Scenario: Customer Support Resolution Agent*

**Stem:**The support agent's `lookup_order` tool returns roughly 40 fields per call, and multi-issue conversations involve several lookups. By turn 30, tool results dominate the context and the agent starts missing customer-stated details. What is the best remedy?
- A) Delete all tool results from history immediately after each turn so they never accumulate
- B) Trim each tool result to the handful of fields relevant to the current issue before it enters the conversation history
- C) Set a `cache_control` breakpoint over the tool results so their token cost is reduced on subsequent calls
- D) Summarize the entire conversation, including the tool results, more frequently as the token count grows

<details><summary>Show answer</summary>

**Answer:** B

**Explanation:** Tool results consume tokens out of proportion to their usefulness; trimming to relevant fields keeps needed facts while removing the bulk that buries them. A discards data the agent may still need for follow-up questions in the same case. C is the wrong layer — caching reduces price on a stable prefix, not the attention burden or token footprint inside the window. D applies lossy summarization to exactly the transactional details that summaries blur first.

</details>

### Q d5-01-q05
*Scenario: Multi-Agent Research System*

**Stem:**A research coordinator sends the same 8,000-token system prompt and few-shot examples on every subagent call, followed by a task instruction that differs per call. The team wants to cut input costs with prompt caching. Which approach uses the feature correctly?
- A) Place a `cache_control` breakpoint after the stable system prompt and few-shot examples
- B) Cache the entire prompt including the final task instruction so every token in every call is discounted
- C) Warm the cache once each morning, since cached prefixes persist for the rest of the day once written
- D) Enable caching to expand the effective context window, allowing longer subagent outputs at the same attention quality

<details><summary>Show answer</summary>

**Answer:** A

**Explanation:** Caching pays off on a byte-identical stable prefix reused within the ~5-minute window — exactly the system prompt plus few-shot block — cutting the cached portion to roughly one tenth of the input price. B fails because the changing final instruction breaks prefix identity, so those tokens never hit cache. C is wrong on lifetime — the cache lasts roughly five minutes, not a day. D confuses cost reduction with capacity: caching changes price, not window size or attention behavior.

</details>


---

## d5-02 — Escalation & Ambiguity Resolution
*Task statement: "5.2 Design effective escalation and ambiguity resolution patterns"*

## Lesson

An agent that never hands off is dangerous, and one that hands off constantly is useless. The exam tests whether you know the three canonical escalation triggers and — just as importantly — the two popular signals that are *not* valid triggers.

Escalate when: (1) the customer explicitly asks for a human — honor it immediately, without attempting one more fix first, because investigating before transferring disrespects the request; (2) policy is ambiguous or silent on the situation — an agent must never invent policy to fill a gap (if the documented policy covers two payment providers and the case involves an undocumented third, that is a handoff, not a judgment call); (3) the agent cannot make meaningful progress.

Do not escalate on negative sentiment or on the model's self-reported confidence. Sentiment does not correlate with case complexity: a furious customer with a simple, in-policy issue should get an acknowledgment of the frustration and a resolution, not a transfer. Self-reported confidence scores are poorly calibrated — models tend to be most overconfident on exactly the hard cases — so a confidence threshold quietly routes the wrong cases both ways.

The diagnostic scenario the official guide uses: an agent achieves 55% first-contact resolution against an 80% target, escalating straightforward cases while attempting complex policy exceptions on its own. The graded fix is to add explicit escalation criteria to the system prompt with few-shot examples demonstrating when to escalate versus resolve autonomously — not a confidence threshold, a classifier, or sentiment analysis.

Ambiguity has its own rule: never guess. If a lookup returns multiple matching customer records, the agent should ask for an additional identifier rather than heuristically picking one (not even the most recently modified). And when escalation happens, hand the human a structured package — customer ID, root cause, what was attempted, recommended action — never a raw transcript and a cold start.

## Key facts

- The three canonical escalation triggers: explicit customer request for a human, policy exceptions or gaps, and inability to make meaningful progress.
- An explicit request for a human is honored immediately; when the issue is within capability but the customer is frustrated, acknowledge the frustration and offer to resolve.
- Sentiment-based escalation and self-reported confidence scores are unreliable proxies — sentiment does not track complexity, and confidence is poorly calibrated.
- Poor escalation calibration (escalating easy cases, attempting hard ones) is fixed with explicit escalation criteria plus few-shot examples in the system prompt.
- When policy is ambiguous or silent on a request, escalate — the agent must not invent policy.
- Multiple matching customer records require asking for an additional identifier, not heuristic selection.
- Escalations should carry a structured handoff (customer ID, root cause, amount, attempted steps, recommended action) rather than a raw transcript.
- Zero records returned from a tool is a valid result, not an error or an automatic escalation trigger.
- The exam weighs confidently answering something that should have escalated as a worse failure than escalating too eagerly.

## Exam traps

- Options that route escalation through a sentiment analyzer or a self-reported confidence threshold — both are named unreliable proxies; the graded answer is explicit criteria with examples.
- "Try to resolve it first, then transfer if that fails" when the customer explicitly asked for a human — immediate handoff is the correct behavior.
- Escalating a frustrated customer whose issue is simple and in-policy — acknowledge and resolve instead.
- Picking one of several matching records by a heuristic such as most-recent activity — the correct move is asking the customer for another identifier.

### Practice Questions — Escalation & Ambiguity Resolution

### Q d5-02-q01
*Scenario: Customer Support Resolution Agent*

**Stem:**A team is writing the escalation section of their support agent's system prompt and wants to list only conditions that genuinely warrant a handoff to a human. Which of the following is a valid escalation trigger?
- A) The customer's messages show strongly negative sentiment across two consecutive turns
- B) The model reports its own confidence in the proposed resolution as below 60%
- C) The conversation has exceeded fifteen turns without the customer confirming resolution
- D) The documented policy is silent on the customer's situation, so resolving it would require the agent to invent policy

<details><summary>Show answer</summary>

**Answer:** D

**Explanation:** A policy gap is one of the three canonical triggers — an agent must never fill a policy silence with its own judgment. A fails because sentiment does not track case complexity; a furious customer with a simple in-policy issue should get an acknowledgment and a resolution. B fails because self-reported confidence is poorly calibrated, and worst on exactly the hard cases. C is an arbitrary length proxy — long conversations can be making steady progress, and short ones can be stuck.

</details>

### Q d5-02-q02
*Scenario: Customer Support Resolution Agent*

**Stem:**Three turns in, a customer writes "just get me a real person." The agent has already identified the issue as a duplicate charge that its `process_refund` tool can fix within policy in under a minute. What should the agent do?
- A) Explain that the issue is simple, process the refund, and then offer a human follow-up if the customer is still unsatisfied
- B) Transfer immediately, passing the human a structured handoff with the customer ID, root cause, and recommended action
- C) Ask the customer why they want a human, in case the underlying concern is something the agent can address directly
- D) Attempt the refund first and transfer only if the tool call fails, since first-contact resolution is the team's primary metric

<details><summary>Show answer</summary>

**Answer:** B

**Explanation:** An explicit request for a human is honored immediately — investigating or fixing first disrespects the request — and the handoff should carry structured context so the human does not cold-start. A and D both make the customer wait through an attempted resolution they explicitly declined. C interrogates the request instead of honoring it, which delays the transfer and adds friction.

</details>

### Q d5-02-q03
*Scenario: Customer Support Resolution Agent*

**Stem:**A deployed support agent achieves 55% first-contact resolution against an 80% target. Transcript review shows it transfers routine password resets to humans while attempting to resolve complex policy-exception refunds on its own. What is the best fix?
- A) Add a self-reported confidence score to each response and escalate whenever the score falls below a tuned threshold
- B) Train a lightweight sentiment classifier on past transcripts and escalate conversations the classifier flags as difficult
- C) Add explicit escalation criteria to the system prompt, with few-shot examples of cases to escalate and cases to resolve
- D) Route every refund-related case to humans and keep only informational queries with the agent until resolution rates improve

<details><summary>Show answer</summary>

**Answer:** C

**Explanation:** The failure is miscalibrated escalation judgment, and the graded fix is explicit criteria plus contrasting examples in the system prompt. A relies on self-reported confidence, which is poorly calibrated and most overconfident on hard cases. B uses sentiment as a proxy for difficulty, and sentiment does not correlate with case complexity. D abandons a large in-policy workload the agent can handle, moving the system further from the 80% target.

</details>

### Q d5-02-q04
*Scenario: Customer Support Resolution Agent*

**Stem:**During identity verification, `get_customer` returns two records matching the caller's name and postal code. The agent needs to look up an order and possibly issue a refund. How should it proceed?
- A) Ask the customer for an additional identifier, such as the email address or order number on the account, and re-query
- B) Select the record with the most recent account activity, since the caller is most likely the active account holder
- C) Escalate to a human immediately, because ambiguous identity resolution is outside the agent's competence
- D) Continue with both records in parallel and let the order lookup disambiguate which account the caller means

<details><summary>Show answer</summary>

**Answer:** A

**Explanation:** With multiple matches the rule is never guess — request another identifier and resolve the ambiguity before acting. B is heuristic selection, which risks operating on (and refunding to) the wrong person's account. C over-escalates a situation the agent can resolve with one clarifying question. D proceeds on unverified identity and could expose one customer's order details to another.

</details>

### Q d5-02-q05
*Scenario: Customer Support Resolution Agent*

**Stem:**A customer opens with an angry message about a late package. The order lookup shows a straightforward in-policy remedy: reship at no charge. The agent's escalation instructions list the standard triggers. Which response best balances customer experience against escalation discipline?
- A) Escalate to a human, since visible anger this early predicts a difficult interaction the agent should not attempt
- B) Offer a goodwill credit above the documented remedy to defuse the anger before processing the reshipment
- C) Process the reshipment silently and keep the reply brief, since engaging with the emotion may escalate it
- D) Acknowledge the frustration explicitly, then resolve the issue with the in-policy reshipment in the same reply

<details><summary>Show answer</summary>

**Answer:** D

**Explanation:** Sentiment is not an escalation trigger; the correct pattern for a frustrated customer with a simple in-policy issue is acknowledge-and-resolve. A escalates on sentiment, an unreliable proxy that wastes human capacity on an easy case. B invents compensation beyond documented policy, which is exactly the policy-gap behavior an agent must avoid. C resolves the mechanics but ignores the customer's stated frustration, degrading the experience the acknowledgment step exists to protect.

</details>


---

## d5-03 — Error Propagation in Multi-Agent Systems
*Task statement: "5.3 Implement error propagation strategies across multi-agent systems"*

## Lesson

In a coordinator/subagent system, what a failing subagent reports upward decides whether the coordinator can recover intelligently or is left blind. The exam's model answer, taken from a scenario where a web-search subagent times out: return structured error context containing the failure type, the exact query that was attempted, any partial results already gathered, and alternative approaches worth trying. With that package the coordinator can retry with a different query, switch sources, or proceed with partial data while honestly annotating the gap.

Three anti-patterns bracket the correct behavior. A generic status like "search unavailable" hides everything the coordinator needs to choose a recovery path. Silently suppressing the error — returning empty results marked as success — is worse: the workflow continues and the final report ships with invisible holes. And letting a raw exception propagate and kill the entire run turns one recoverable failure into total loss. Between "hide it" and "crash everything" sits the graded answer: report it, structured.

Recovery should also happen at the right layer. Subagents handle transient failures (a network timeout) locally with a retry, without involving the coordinator; only errors they cannot resolve get propagated. This layering depends on a distinction Domain 5 tests repeatedly: an access failure (a timeout, requiring a retry decision) is not the same thing as a valid empty result. A search that succeeds and finds zero matches is a legitimate answer — labeling it an error triggers pointless retry loops, while labeling a real failure as "no results" creates silent data gaps.

Finally, honesty must survive synthesis. When some inputs failed or were partial, the synthesis output should carry coverage annotations distinguishing well-supported findings from areas where evidence is missing. When one subagent among several fails midway, the correct recovery is a targeted retry of only the failed subagent — siblings may already have committed side effects that must not be repeated. Honest uncertainty beats false completeness.

## Key facts

- Structured error context — failure type, attempted query, partial results, and alternative approaches — enables intelligent coordinator recovery.
- Generic error statuses ("operation failed", "search unavailable") hide the context the coordinator needs to choose a recovery path.
- Silently suppressing errors and terminating the whole workflow on a single failure are both anti-patterns; report the failure in structured form instead.
- Subagents implement local recovery for transient failures only (e.g., retrying a timeout) and propagate only errors they cannot resolve.
- Distinguish access failures (timeouts needing retry decisions) from valid empty results — zero matches from a successful search is a result, not an error.
- Conflating empty results with errors causes endless retries; conflating errors with empty results causes silent data gaps in the final output.
- Synthesis output should include coverage annotations marking which findings are well supported and where the gaps are.
- When one subagent fails partway, retry only the failed subagent — successful siblings may have side effects that must not be repeated.

## Exam traps

- A subagent returning a bare "search failed" or empty success — the graded answer always names the four-part structured error context (failure type, what was attempted, partial results, alternatives).
- Treating zero search results as a failure to retry with new parameters — a valid empty result is not an error.
- Rerunning every subagent after one fails — the blanket retry repeats side effects; retry only the failed one.
- Halting the entire workflow (or shipping the report silently incomplete) after a single recoverable subagent failure — proceed with partials and annotate coverage honestly.

### Practice Questions — Error Propagation in Multi-Agent Systems

### Q d5-03-q01
*Scenario: Multi-Agent Research System*

**Stem:**A web-search subagent in a research pipeline hits a provider timeout partway through its assignment after collecting some results. What should it return to the coordinator?
- A) An empty result set with a success status, so the pipeline continues without interruption
- B) A structured error report with the failure type, query attempted, partial results, and suggested alternatives
- C) A concise status string such as "search unavailable" so the coordinator's parsing logic stays simple
- D) Nothing — it should raise the exception so the whole run halts and an operator can inspect the failure state directly

<details><summary>Show answer</summary>

**Answer:** B

**Explanation:** The four-part structured error context is what lets the coordinator retry differently, switch sources, or proceed with partials while annotating the gap. A silently suppresses the failure, shipping a report with invisible holes. C hides everything the coordinator needs to choose a recovery path behind a generic status. D turns one recoverable failure into loss of the entire run.

</details>

### Q d5-03-q02
*Scenario: Multi-Agent Research System*

**Stem:**A search subagent completes normally but finds zero documents matching its assigned query about a niche regulation. The coordinator's error handler is about to classify this as a failure and schedule a retry with modified parameters. Why is that classification wrong?
- A) Retries should always be handled inside the subagent, so the coordinator classifying anything is a layering violation
- B) Zero results should be escalated to a human researcher rather than retried, since automation cannot judge relevance
- C) A search that succeeds and finds zero matches is a legitimate result, not an error
- D) The subagent should have broadened its own query until it found at least one match before reporting back

<details><summary>Show answer</summary>

**Answer:** C

**Explanation:** The access-failure-versus-empty-result distinction is central: zero matches from a successful search is a valid answer, and mislabeling it as an error causes endless retries. A overstates the layering rule — subagents retry transient failures locally, but the coordinator legitimately makes recovery decisions for propagated errors. B escalates a normal outcome that needs no human. D pressures the subagent to manufacture matches, distorting the finding that nothing relevant exists.

</details>

### Q d5-03-q03
*Scenario: Customer Support Resolution Agent*

**Stem:**A support coordinator decomposes a multi-issue complaint and spawns three parallel subagents: one processes a refund, one updates the shipping address, and one drafts a goodwill message. The address-update subagent fails on an unresolvable API error; the refund subagent has already completed its `process_refund` call. What is the correct recovery?
- A) Rerun all three subagents from the top so the workflow state is guaranteed consistent
- B) Abort the whole workflow and hand the customer to a human with the raw transcript
- C) Skip the address update and finish the case, since two of three tasks succeeded
- D) Retry only the failed address-update subagent, leaving the completed siblings untouched

<details><summary>Show answer</summary>

**Answer:** D

**Explanation:** Targeted retry of only the failed subagent is required because successful siblings have committed side effects — rerunning them would issue a second refund. A repeats the refund, a concrete duplicated side effect. B discards recoverable work and violates structured-handoff practice by passing a raw transcript. C silently drops a task the customer asked for, leaving the address wrong without anyone knowing.

</details>

### Q d5-03-q04
*Scenario: Multi-Agent Research System*

**Stem:**An architect is deciding where retry logic for transient network timeouts should live in a coordinator/subagent research system. Which placement follows the correct error-handling layering?
- A) Subagents retry transient failures like timeouts locally and propagate upward only the errors they cannot resolve themselves
- B) All errors, including transient timeouts, propagate to the coordinator so recovery decisions are centralized and observable in one place
- C) A dedicated error-handling subagent receives every failure from its siblings and decides the recovery strategy for each
- D) Subagents absorb all errors silently and return whatever partial data they have, keeping the coordinator's logic simple

<details><summary>Show answer</summary>

**Answer:** A

**Explanation:** The layering rule is local recovery for transient failures, propagation only for unresolvable ones — the coordinator should not be interrupted for a retryable blip. B floods the coordinator with noise it cannot act on better than the subagent that hit the timeout. C adds a peer-to-peer error channel, breaking hub-and-spoke routing through the coordinator. D is silent suppression, which converts failures into invisible data gaps.

</details>

### Q d5-03-q05
*Scenario: Multi-Agent Research System*

**Stem:**Two of five research subagents have failed permanently after local retries, and the stakeholder deadline for the synthesized report is in an hour. The other three returned solid findings. What should the coordinator do?
- A) Rerun the full five-subagent pipeline once more, since a clean run may still complete before the deadline
- B) Deliver the report built from the three successful streams, presented as complete so stakeholders are not distracted by pipeline internals
- C) Synthesize the three successful streams now, with coverage annotations marking where evidence is missing
- D) Hold the report until the two failed streams can be repaired, since an incomplete analysis is worse than a late one

<details><summary>Show answer</summary>

**Answer:** C

**Explanation:** Honest partial delivery — proceed with what succeeded and annotate coverage gaps explicitly — beats both false completeness and total delay. A repeats work in the three healthy streams and gambles the deadline on an unchanged failure cause. B ships silent holes; readers will treat missing areas as investigated and empty. D turns a recoverable partial outcome into a missed deadline when annotated partials would serve the decision.

</details>


---

## d5-04 — Context in Large Codebase Exploration
*Task statement: "5.4 Manage context effectively in large codebase exploration"*

## Lesson

Long exploration sessions over a big codebase have a recognizable failure signature: the agent starts giving inconsistent answers and describing "typical patterns" of how such code usually works instead of the actual classes it read an hour ago. That symptom means the working memory of your specific code has degraded under accumulated file reads, greps, and dead ends — and the fixes are architectural, not "try asking again."

The first lever is delegation. Spawn subagents to investigate specific questions — each gets its own isolated context, does the noisy reading, and returns only a compact summary — while the main agent preserves its coordination context. Because subagents start blank, seed them deliberately: summarize the key findings from one exploration phase and inject that summary into each new subagent's initial context rather than letting them rediscover everything.

The second lever is persistence outside the context window. Scratchpad files on disk record key findings — function signatures, mapping rules, dependency notes — as they are discovered; the agent (or a fresh subagent) rereads the scratchpad when a later question touches that ground, recovering high-fidelity detail that would otherwise have blurred. The same idea scales up to crash recovery: have each agent periodically export structured state (completed items, active findings) to a known location as a manifest the coordinator loads on resume, so a crash costs minutes rather than the whole run.

Within a live session, the `/compact` command reduces context usage by stripping verbose discovery logs while keeping the thread going. But when most of the accumulated context is stale — file reads from before a weekend of commits, abandoned approaches — the reliable move is to start a fresh session seeded with a dense structured summary of prior findings rather than resuming a cluttered one. Resumed stale tool results are how agents come to confidently edit line numbers that no longer exist.

## Key facts

- Context degradation symptom: in extended sessions the model gives inconsistent answers and references "typical patterns" instead of the actual code it read.
- Spawn subagents to investigate specific questions so verbose exploration output stays isolated while the main agent preserves coordination context.
- Subagents start with empty context — summarize key findings from earlier phases and inject the summary into each subagent's initial context.
- Scratchpad files persist key findings (signatures, mappings, notes) across context boundaries; agents reference them for subsequent questions.
- Structured state persistence enables crash recovery: each agent exports state to a known location as a manifest the coordinator loads on resume.
- Use `/compact` to strip verbose discovery logs and reduce context usage during extended exploration sessions.
- When prior context is largely stale, a fresh session seeded with a dense structured summary beats resuming a cluttered session — stale tool results cause hallucinated edits.
- Don't read every file upfront: build understanding incrementally so exploration output doesn't exhaust the window before analysis begins.

## Exam traps

- "Just continue in the same session" (or "use a bigger context window") when the agent has begun answering from generic patterns — the graded fixes are delegation, scratchpads, `/compact`, or a summary-seeded fresh session.
- Resuming a stale session after the codebase changed and trusting Friday's file reads — hallucinated line numbers follow; reseed a fresh session instead.
- Having subagents rediscover the codebase from scratch when the coordinator already holds phase findings — inject a findings summary into their initial context.
- Keeping all state in-context with no exported manifests, so one crash loses the entire exploration.

### Practice Questions — Context in Large Codebase Exploration

### Q d5-04-q01
*Scenario: Code Generation with Claude Code*

**Stem:**Three hours into a refactoring session across a large monorepo, Claude Code starts describing how "repository classes typically handle caching" instead of citing the actual `CacheRepository` implementation it read earlier, and its answers about the same module contradict each other. What does this symptom indicate, and what is the right response?
- A) The model is hallucinating due to sampling randomness — set temperature to zero and re-ask the questions
- B) The context has degraded under accumulated file reads and dead ends — the fix is architectural: delegate, compact, or reseed a fresh session
- C) The codebase exceeds what the model can reason about — read every relevant file again at the start of each new question
- D) The session needs a larger context window — switch to a model with a bigger window and continue in place, since extra capacity restores recall of earlier reads

<details><summary>Show answer</summary>

**Answer:** B

**Explanation:** Generic-pattern answers plus inconsistency is the signature of context degradation, and the graded fixes are structural (subagent delegation, scratchpads, /compact, or a summary-seeded fresh session). A misattributes a context problem to sampling; determinism does not restore blurred specifics. C re-floods the window with reads, accelerating the same degradation. D assumes window size fixes attention quality, which it does not.

</details>

### Q d5-04-q02
*Scenario: Code Generation with Claude Code*

**Stem:**On Friday an engineer ended a long Claude Code session full of file reads and greps mid-migration. Over the weekend, teammates merged forty commits touching the same modules. Monday morning, how should the engineer continue the work?
- A) Resume the Friday session with `--resume` so none of the accumulated understanding is lost
- B) Run `/compact` on the resumed session first, then continue, since compaction removes the outdated portions
- C) Resume the session but instruct the agent to re-read any file before editing it, keeping the old context as background
- D) Start a fresh session seeded with a dense structured summary of Friday's findings, letting current file reads rebuild the details

<details><summary>Show answer</summary>

**Answer:** D

**Explanation:** Most of the accumulated context is now stale, and resumed stale tool results are how agents confidently edit line numbers that no longer exist — a fresh session seeded with a structured summary is the reliable move. A carries forty commits' worth of wrong file contents forward as trusted context. B misunderstands /compact, which strips verbosity but cannot tell current reads from outdated ones. C keeps contradictory old reads in context, inviting the model to mix Friday's code with Monday's.

</details>

### Q d5-04-q03
*Scenario: Multi-Agent Research System*

**Stem:**A coordinator has finished phase one of a codebase investigation and holds a rich picture of the module boundaries. For phase two it will spawn several analysis subagents. How should the phase-one knowledge reach them?
- A) Summarize the key phase-one findings and inject that summary into each subagent's initial prompt
- B) No transfer step is needed — subagents spawned by the coordinator inherit its conversation history automatically
- C) Let each subagent rediscover the codebase independently so its conclusions are not biased by the coordinator's framing
- D) Paste the coordinator's full phase-one transcript, including every file read, into each subagent's prompt for maximum fidelity

<details><summary>Show answer</summary>

**Answer:** A

**Explanation:** Subagents start blank — context must be explicitly passed — and a deliberate findings summary is the efficient seed. B is false: there is no automatic inheritance or shared memory between coordinator and subagents. C burns each subagent's window on redundant rediscovery the coordinator already paid for. D transfers the noise along with the signal, front-loading each subagent with the verbose reads that degrade context in the first place.

</details>

### Q d5-04-q04
*Scenario: Code Generation with Claude Code*

**Stem:**A team runs a multi-agent overnight job that explores and annotates a large legacy codebase. Twice this month the container crashed at around 3 a.m. and the entire night's exploration was lost. What practice prevents that loss?
- A) Commit the working tree to git after each agent action so the repository always reflects the latest exploration
- B) Keep each agent's findings in its own context window and extend the job timeout so crashes become less likely
- C) Have each agent periodically export structured state to a manifest that the coordinator loads on resume
- D) Rely on session resumption after restart, since the harness can reopen each agent's previous conversation

<details><summary>Show answer</summary>

**Answer:** C

**Explanation:** Periodic structured-state manifests turn a crash into a minutes-long resume instead of a lost run. A captures code changes but not the exploration findings — signatures, mappings, notes — which live outside the working tree. B leaves all state in volatile context, which is exactly what a crash destroys. D depends on the crashed process's sessions surviving intact and still leaves no coordinator-readable record of overall progress.

</details>

### Q d5-04-q05
*Scenario: Code Generation with Claude Code*

**Stem:**Mid-session, a Claude Code context is nearly full — mostly verbose grep output and file listings from earlier discovery — but every finding still reflects the current state of the repository and the agent is actively mid-task. What is the best next step?
- A) Start a fresh session immediately, since a nearly full context is unreliable regardless of freshness
- B) Run `/compact` to strip the verbose discovery logs while keeping the live thread and its current findings
- C) Manually delete the oldest half of the conversation, since age is the best proxy for irrelevance
- D) Continue without intervention — the window has not actually overflowed yet, so nothing is lost

<details><summary>Show answer</summary>

**Answer:** B

**Explanation:** When accumulated context is bulky but still current, /compact is the fitted tool: it reduces usage by stripping verbosity without abandoning the in-flight thread. A applies the fresh-session remedy meant for stale context, paying an unnecessary reseeding cost mid-task. C deletes by age rather than relevance, risking the early findings the task still depends on. D lets the session run into the degradation zone near the limit, where attention quality falls before the hard cutoff.

</details>


---

## d5-05 — Human Review & Confidence Calibration
*Task statement: "5.5 Design human review workflows and confidence calibration"*

## Lesson

Once an extraction pipeline reports high accuracy, the tempting move is to automate the high-confidence lane and stop looking. Domain 5 tests why that instinct fails and what a defensible review workflow looks like.

The first hazard is the aggregate metric. A pipeline can show 97% overall accuracy while performing at 60% on one rare but business-critical document type — the average simply drowns the segment. Before automating anything, validate accuracy broken down by document type and by field, and only automate lanes whose segment-level performance actually holds up.

The second hazard is trusting confidence you never audited. High-confidence extractions still contain errors, and because nobody reviews them, those errors are invisible by construction. The graded remedy is stratified random sampling: continuously pull a random sample from the high-confidence stream and measure its real error rate. This is the only way to detect a new class of confident hallucination after it appears.

Confidence itself must be produced and calibrated at the right granularity. Have the model output field-level confidence scores — not just one score for the whole document, since a document can be 95% trivial fields and one hard, wrong one. Then calibrate the review thresholds against a labeled validation set: a raw score is meaningless until you've measured what error rate each score band actually corresponds to on data with known answers. With calibrated field-level scores, routing becomes mechanical — extractions with low model confidence or ambiguous source content go to human review, and scarce reviewer attention concentrates on historically weak fields and document types instead of being spread uniformly.

Remember the calibration caveat from the escalation topic: self-reported confidence is a poor autonomous decision signal precisely because it is uncalibrated out of the box. The workflow here is what makes confidence usable — labeled data, measured thresholds, segment-level validation, and a permanent audit stream over the lane you automated.

## Key facts

- Aggregate accuracy metrics (e.g., 97% overall) can mask poor performance on specific document types or fields; validate by document type and by field before automating.
- Stratified random sampling of high-confidence extractions measures the true error rate in the lane no human normally reviews.
- Ongoing sampling of the automated lane is what detects novel confident-hallucination patterns after deployment.
- Confidence should be output at field level, not only per document — one wrong hard field hides inside an otherwise easy document.
- Calibrate review thresholds against a labeled validation set; uncalibrated raw scores do not map to known error rates.
- Route extractions with low model confidence or ambiguous source content to human review.
- Prioritize scarce reviewer attention on historically low-confidence fields, weak document types, and contradiction cases.

## Exam traps

- "97% accurate, so auto-approve high-confidence extractions and move on" — the aggregate may hide a failing segment; segment-level validation and continued sampling are the graded answer.
- Reviewing only low-confidence extractions and never auditing the high-confidence stream — errors there are invisible without stratified random sampling.
- Using a single document-level confidence score (or an arbitrary uncalibrated threshold) for routing — field-level scores calibrated on labeled data are required.
- Treating the model's self-reported confidence as trustworthy without calibration — it is a proxy that must be measured against known answers first.

### Practice Questions — Human Review & Confidence Calibration

### Q d5-05-q01
*Scenario: Structured Data Extraction*

**Stem:**An invoice-extraction pipeline reports 97% overall accuracy on the validation run, and the product owner wants to auto-approve everything above a confidence cutoff starting Monday. What must the team verify first?
- A) Accuracy broken down by document type and by field, since an aggregate figure can hide a segment performing far worse than the average
- B) That the few-shot examples in the extraction prompt cover every field, since better prompting will lift the 97% before launch
- C) That the confidence cutoff is at least 99%, since a stricter threshold guarantees the automated lane is safe
- D) That the model version is pinned, since accuracy figures are only meaningful against a frozen model

<details><summary>Show answer</summary>

**Answer:** A

**Explanation:** The aggregate-metric hazard is the tested point: 97% overall can coexist with 60% on a rare, business-critical document type, so segment-level validation must precede automation. B improves the pipeline but does not answer whether any segment is failing behind the average. C assumes uncalibrated raw scores map to safety, which they do not. D is sound hygiene but irrelevant to whether the current figure conceals a weak segment.

</details>

### Q d5-05-q02
*Scenario: Structured Data Extraction*

**Stem:**Six months after launch, only low-confidence extractions get human review; the high-confidence lane flows straight to the database. An auditor asks how the team would notice if the model developed a new pattern of confident but wrong extractions. What is the correct mechanism?
- A) It is unnecessary — high confidence means the calibration already performed at launch continues to guarantee low error
- B) Compare the outputs of two different models and flag disagreements, since independent agreement implies correctness
- C) Tighten the review threshold so more borderline extractions receive human eyes
- D) Continuously pull a stratified random sample from the high-confidence stream and measure its real error rate against human review

<details><summary>Show answer</summary>

**Answer:** D

**Explanation:** Errors in an unreviewed lane are invisible by construction, and ongoing stratified random sampling is the only mechanism that detects a new class of confident hallucination after it appears. A assumes launch-time calibration holds forever, which drift defeats. B adds cost and still misses correlated errors both models share, and it is not the graded audit mechanism. C reviews more borderline cases but never touches the high-confidence lane where the hypothesized failure lives.

</details>

### Q d5-05-q03
*Scenario: Structured Data Extraction*

**Stem:**A contract-extraction system emits one confidence score per document. A twenty-field contract scores 0.96 and skips review, yet its single hardest field — the liability cap — was extracted wrong. The nineteen trivial fields dominated the score. What is the structural fix?
- A) Lower the document-level review threshold to 0.98 so documents like this one fall into the review queue
- B) Run the extraction twice and only auto-approve documents where both passes agree on every field
- C) Have the model output field-level confidence scores and route individual low-confidence fields to review
- D) Send every contract to human review, since legal documents are too high-stakes for confidence-based routing

<details><summary>Show answer</summary>

**Answer:** C

**Explanation:** The granularity is the flaw: a document score averages away the one field that matters, and field-level confidence lets routing catch it directly. A still averages, so easy fields keep masking the hard one at any document-level threshold. B doubles cost and self-consistent errors pass both times, so agreement is not correctness. D abandons routing entirely, spending scarce reviewer attention uniformly instead of where risk concentrates.

</details>

### Q d5-05-q04
*Scenario: Structured Data Extraction*

**Stem:**A team is choosing the confidence threshold below which extractions go to human review. One engineer proposes 0.8 "because that is what everyone uses." What makes a threshold actually meaningful?
- A) Setting it so the resulting review volume exactly matches the reviewer headcount available each day
- B) Calibrating it against a labeled validation set, so each score band maps to a measured error rate on data with known answers
- C) Asking the model to justify each score in prose, then trusting scores whose justifications read as sound
- D) Adopting the industry-standard 0.8 as proposed, since consistency with common practice eases audits

<details><summary>Show answer</summary>

**Answer:** B

**Explanation:** A raw score is meaningless until you have measured what error rate each band corresponds to on labeled data — calibration is what turns a number into a routing decision. A sizes the queue to staffing rather than to accuracy, silently accepting whatever error rate falls outside capacity. C substitutes persuasive-sounding text for measurement; fluent justifications are not calibration. D imports a number with no relationship to this model, this document mix, or this error tolerance.

</details>

### Q d5-05-q05
*Scenario: Structured Data Extraction*

**Stem:**After calibration, a document pipeline has two reviewers for thousands of daily extractions. The team debates how to spend that scarce attention. Which allocation gives the most reliability per reviewer-hour?
- A) Spread reviews uniformly at random across all extractions so that every document type and every confidence band has an equal chance of inspection
- B) Assign reviewers exclusively to the newest document types, since mature types have already proven themselves
- C) Review every low-confidence extraction and nothing else, since that is where the model itself signals doubt
- D) Focus on weak fields and document types, contradictions, and low-confidence cases, plus a small random audit of the high-confidence lane

<details><summary>Show answer</summary>

**Answer:** D

**Explanation:** Reviewer attention should be prioritized where errors historically concentrate — weak fields, weak document types, contradictions — while a random audit slice keeps the automated lane honest. A spends most hours on documents that are almost always right, buying little error detection. B ignores that mature types can regress and that known-weak segments still need coverage. C leaves the high-confidence lane entirely unaudited, so confident errors remain invisible.

</details>


---

## d5-06 — Provenance & Uncertainty in Multi-Source Synthesis
*Task statement: "5.6 Preserve information provenance and handle uncertainty in multi-source synthesis"*

## Lesson

In a multi-agent research system, findings flow from search agents through summarization into a final synthesized report — and every compression step is a place where attribution can quietly die. A claim that entered the pipeline attached to a specific document leaves it as an unattributed assertion, and by the time a reader asks "says who?", nobody can answer. The exam's structural fix: require subagents to emit structured claim-source mappings — each claim paired with its source URL or document name, a relevant excerpt, and the publication date — and require every downstream agent to preserve and merge those mappings rather than flattening them into prose. Provenance survives only if the hand-off format forces it to.

The second tested skill is handling disagreement honestly. When two credible sources state conflicting statistics, the wrong moves are arbitrarily selecting one, averaging them, or dropping the inconvenient value. The graded behavior is to complete the analysis with both values included and the conflict explicitly annotated with source attribution, leaving reconciliation to the coordinator or a human. At the report level, the same honesty becomes structure: explicit sections separating well-established findings from contested or thinly-supported ones, so certainty claims are visible rather than implied.

Temporal context is the classic trap inside this topic. A figure from 2021 and a different figure from 2024 are not a contradiction — they are a trend. But if publication or data-collection dates were stripped during summarization, the synthesis agent sees two "conflicting" numbers and may flag a hallucinated inconsistency or discard a correct value. That is why dates are a required field in subagent structured outputs, not optional metadata.

Finally, format is part of fidelity. Financial data and schemas should be rendered as tables or structured JSON, narrative findings as prose, technical results as lists — flattening every content type into uniform paragraphs destroys the structure that made the information usable.

## Key facts

- Source attribution is lost during summarization steps when findings are compressed; unstructured hand-offs are where provenance dies.
- Subagents should output structured claim-source mappings (source URL or document name, relevant excerpt, publication date) that downstream agents must preserve.
- Conflicting statistics from credible sources are annotated with both values and both attributions — never arbitrarily selected, averaged, or silently dropped.
- Document analysis should be completed with conflicting values included and explicitly annotated, deferring reconciliation to the coordinator or a human.
- Reports should structurally separate well-established findings from contested or weakly-supported ones.
- Publication or data-collection dates are required in structured outputs; temporal differences otherwise get misread as contradictions.
- A 2021 statistic differing from a 2024 statistic is temporal progression, not a conflict to resolve.
- Render each content type natively in synthesis output (tables or JSON for data/schemas, prose for narrative, lists for technical findings) instead of uniform flattened prose.

## Exam traps

- "Pick the more credible source" or "use the average" when two credible sources disagree — the graded answer annotates the conflict with both values and attributions.
- Flagging a contradiction between figures from different years — check dates first; it's likely a trend, and the fix is requiring dates in structured outputs.
- Passing raw summarized text between agents and expecting citations to survive — only enforced claim-source mapping structures preserve attribution.
- Presenting contested and well-established findings with equal confidence in one undifferentiated report section.

### Practice Questions — Provenance & Uncertainty in Multi-Source Synthesis

### Q d5-06-q01
*Scenario: Multi-Agent Research System*

**Stem:**In a research pipeline, search subagents cite sources in their prose, but after two summarization hops the final report contains claims nobody can trace back to a document. What is the structural fix?
- A) Require subagents to emit structured claim-source mappings and require downstream agents to preserve and merge them
- B) Instruct the synthesis agent to append a bibliography of every source any subagent consulted at the end of the report
- C) Add a post-processing pass in which a citation agent rereads the finished report and attaches the most likely source to each claim
- D) Keep every subagent's full transcript in the coordinator's context so the original citations are always available for reference

<details><summary>Show answer</summary>

**Answer:** A

**Explanation:** Provenance survives only if the hand-off format forces it: structured claim-source mappings — each claim paired with its source URL or document name, a relevant excerpt, and the publication date — preserved at every hop keep each claim attached to its origin. B lists sources without binding any claim to any of them, so "says who?" still has no answer. C guesses attribution after the link has already been destroyed, which invents rather than preserves provenance. D bloats the coordinator's context with raw transcripts and still leaves the summarization hops free to drop citations.

</details>

### Q d5-06-q02
*Scenario: Multi-Agent Research System*

**Stem:**An analysis subagent finds that two credible industry reports state materially different market-share figures for the same company in the same year. Its output feeds the synthesis agent. What should the subagent do?
- A) Report the figure from the report with the stronger reputation, noting internally that the other was considered
- B) Include both figures with their attributions, annotate the conflict, and leave reconciliation downstream
- C) Report the midpoint of the two figures so the synthesis is not skewed toward either source
- D) Omit both figures and mark market share as unavailable, since conflicting data cannot support a reliable claim

<details><summary>Show answer</summary>

**Answer:** B

**Explanation:** The graded behavior for credible-source disagreement is both values, both attributions, an explicit conflict annotation, and deferred reconciliation. A arbitrarily selects a winner, hiding a real disagreement behind one agent's credibility heuristic. C invents a number neither source published, which is fabrication dressed as neutrality. D discards usable evidence entirely when an annotated conflict would inform the decision better than a gap.

</details>

### Q d5-06-q03
*Scenario: Structured Data Extraction*

**Stem:**A synthesis stage flags a "contradiction": one extracted document says a compliance fine cap is $2M, another says $10M. A human check shows the first document is from 2021 and the second from 2024 — the cap was raised. The dates had been stripped during an earlier summarization step. What prevents this failure class?
- A) Instruct the synthesis agent to prefer whichever figure comes from the document with the larger sample or scope
- B) Escalate every detected numeric conflict to a human reviewer so hallucinated inconsistencies are caught manually
- C) Make publication or data-collection dates a required field in the structured outputs passed between stages
- D) Re-run the extraction on both documents whenever a conflict is detected, since a second pass usually resolves the discrepancy

<details><summary>Show answer</summary>

**Answer:** C

**Explanation:** Figures from different years are a trend, not a contradiction — but only if dates survive the pipeline, which is why they are required metadata, not optional. A applies a credibility heuristic to what is not actually a conflict. B catches the symptom at human expense on every numeric difference instead of removing the cause. D re-extracts the same date-stripped values and rediscovers the same false conflict.

</details>

### Q d5-06-q04
*Scenario: Multi-Agent Research System*

**Stem:**A coordinator is designing the final report format for a research system whose findings vary widely in evidential support — some claims are corroborated by many sources, others rest on a single thin one. How should the report communicate this?
- A) With explicit sections that structurally separate well-established findings from contested or thinly-supported ones
- B) In a single uniform narrative with a consistent confident tone, since hedging language undermines reader trust in the whole report
- C) By excluding thinly-supported findings entirely, so everything in the report meets the same evidentiary bar
- D) By appending a numeric confidence percentage to every individual sentence in the report

<details><summary>Show answer</summary>

**Answer:** A

**Explanation:** Report-level honesty is structural: separating well-supported from contested findings makes the certainty distinction visible to readers. B presents weak and strong claims with equal confidence, exactly the undifferentiated-section trap. C hides potentially decision-relevant leads instead of presenting them with an honest support label. D drowns readers in per-sentence pseudo-precision that the underlying evidence cannot justify and readers cannot act on.

</details>

### Q d5-06-q05
*Scenario: Structured Data Extraction*

**Stem:**A pipeline extracts financial tables, narrative risk discussion, and technical configuration details from filings, then a synthesis agent merges everything into flowing paragraphs "for a consistent voice." Downstream analysts complain the numbers are now hard to verify and the configurations hard to apply. What should change?
- A) Keep the uniform prose but add an appendix that restates the key numbers, preserving the consistent voice for the main body
- B) Convert the entire synthesis output to JSON, since a single machine-readable format serves every consumer
- C) Render everything as tables, since tables are the most verifiable format for extracted data
- D) Render each content type natively — tables for financial data, prose for narrative, lists for technical details

<details><summary>Show answer</summary>

**Answer:** D

**Explanation:** Format is part of fidelity: each content type keeps its usable structure only when rendered natively, and uniform flattening is the named anti-pattern. A leaves the primary output degraded and forks the numbers into two places that can drift apart. B forces narrative discussion into a structure that strips its meaning for human readers. C does the same in the other direction, mangling prose findings into cells that misrepresent them.

</details>


---
