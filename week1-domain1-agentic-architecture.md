# Week 1 — Domain 1: Agentic Architecture & Orchestration (27%)

## d1-01 — Agentic Loops
*Task statement: "1.1 Design and implement agentic loops for autonomous task execution"*

## Lesson

Claude itself is stateless: it does not remember previous API calls, does not run loops on Anthropic's side, and does not execute tools. An agent exists because *your code* wraps the Messages API in a loop. Each cycle works the same way: you send the conversation history (plus a `tools` list), the model responds, and your code inspects the `stop_reason` field on the response. That single field drives all control flow. If `stop_reason` is `"tool_use"`, the model is asking you to run a tool — you pull the tool name and arguments off the response, execute the tool locally, append the result to the conversation history as a tool result message, and call the API again with the updated history. If `stop_reason` is `"end_turn"`, the model has finished and the loop exits.

Appending tool results back into history is what makes the loop work. The model has no memory outside the conversation, so if you execute a tool but never return the result, the model cannot learn what happened and will typically retry the same call. Equally important: what the agent does *next* is decided by the model reasoning over the updated conversation — not by a pre-configured decision tree or hardcoded routing in your application code. That model-driven decision-making is the defining property of an agentic loop.

The exam cares because this loop underlies every Claude surface — the Agent SDK, Claude Code, and anything you build on the raw API — and because the official guide names specific termination anti-patterns. Expect questions showing a loop with one step missing (inspect, execute, or append) and asking you to name the broken step, and questions offering tempting but wrong ways to decide when the agent is done.

## Key facts

- Loop lifecycle: send request → inspect `stop_reason` → execute requested tools → return results into the conversation → repeat.
- `stop_reason: "tool_use"` means the model is requesting tool execution; `stop_reason: "end_turn"` means the model is finished and the loop should exit.
- Tool results must be appended to the conversation history so the model can reason about its next action; the model is stateless between API calls.
- If you skip the inspect step, the agent goes silent after one tool call; if you skip the append step, the model never sees the result and retries the same tool.
- The next action is chosen by model-driven decision-making over the accumulated context, not by pre-configured decision trees or hardcoded routes.
- The model can emit conversational text *alongside* a `tool_use` stop reason — the presence of assistant text is never a completion signal.
- A hard iteration cap is acceptable only as a fail-safe against runaway loops; it must never be the primary stop mechanism.
- Official anti-patterns: parsing natural-language phrases ("I'm done", "task complete") for termination; arbitrary iteration caps as the primary stop; checking assistant text as a completion indicator.

## Exam traps

- Any option that terminates the loop by regex/string-matching the assistant's text ("task complete") is wrong — the model may say "finished step one, moving to step two" and the loop breaks mid-task.
- "Stop after N iterations" offered as the loop's control mechanism is wrong; `end_turn` drives control flow, caps are only a safety net.
- Options where a decision tree or hardcoded route determines the next tool call are wrong — the correct answer is that tool results enter the conversation and the model reasons about what to do next.
- Code-snippet questions with one loop step missing: name the dropped step (inspect `stop_reason`, execute the tool, or append the result) rather than a plausible-sounding unrelated fix.

### Practice Questions — Agentic Loops

### Q d1-01-q01
*Scenario: Customer Support Resolution Agent*

**Stem:**Your support agent requests `lookup_order`, your application executes it and receives the order data, but on the next API call the model requests the identical `lookup_order` call again — and keeps doing so until the process is killed. What is the most likely defect in the agentic loop?
- A) The system prompt lacks an instruction telling the model not to repeat tool calls it has already made
- B) The loop is missing an iteration cap, which would have detected the repetition and terminated cleanly
- C) The tool result is never appended to the conversation history, so the model never sees that the call succeeded
- D) The `lookup_order` description is too vague, causing the model to select it repeatedly over other tools

<details><summary>Show answer</summary>

**Answer:** C

**Explanation:** The model has no memory between API calls; if an executed tool's result never enters the conversation history, the model cannot learn what happened and typically re-issues the same call — this is the documented symptom of a skipped append step. A is the wrong layer: no prompt wording can compensate for a result the model literally never sees. B is the named anti-pattern of treating a cap as a control mechanism — it would mask the bug, not fix it. D misdiagnoses a loop-plumbing defect as a tool-selection problem; the model is choosing the right tool, it just never receives the result.

</details>

### Q d1-01-q02
*Scenario: Multi-Agent Research System*

**Stem:**In your research system, an engineer proposes ending the coordinator's agentic loop whenever the model's response text contains the phrase "research complete." During review you're asked to recommend the correct termination mechanism. What should drive loop exit?
- A) Exit the loop when the API response's `stop_reason` field is `"end_turn"` rather than `"tool_use"`
- B) Keep the text check but expand it to a list of completion phrases so paraphrases are also caught
- C) Cap the loop at fifteen iterations, the maximum any research task has needed in testing
- D) Instruct the model to emit a dedicated `DONE` token as its final word and check for that token each turn

<details><summary>Show answer</summary>

**Answer:** A

**Explanation:** The `stop_reason` field is the single signal that drives loop control flow: `"end_turn"` means the model is finished, `"tool_use"` means it wants another tool executed. B and D are both variants of the named anti-pattern of parsing natural-language output for termination — the model can say "research complete for phase one" mid-task, and a magic token is still probabilistic text the model may forget or emit early. C is the other named anti-pattern: an iteration cap is only a runaway fail-safe, never the primary stop mechanism.

</details>

### Q d1-01-q03
*Scenario: Developer Productivity with Claude*

**Stem:**Your Agent SDK productivity assistant is asked to find all callers of a deprecated function. The app sends the request, prints the assistant's opening text ("I'll search the codebase..."), and then exits — the model had requested a Grep call that was never run, and the task never completes. What fix repairs the loop?
- A) Raise `max_tokens` so the model can complete the entire search analysis within a single response
- B) Add a system-prompt instruction telling the model to keep working until the task is fully done
- C) Replace the loop with a decision tree that maps "find callers" queries to a fixed Grep-then-Read tool sequence
- D) Check `stop_reason` after each response and, on `"tool_use"`, run the tool, append the result, and re-call the API

<details><summary>Show answer</summary>

**Answer:** D

**Explanation:** The app is skipping the inspect step — it treats every response as final, so the loop goes silent after the model's first tool request; checking `stop_reason` and continuing the cycle (execute, append, re-call) is exactly the missing lifecycle step. A misunderstands the architecture: the model cannot execute Grep itself no matter how many tokens it has. B is a prompt-layer fix for a code-layer defect — the model already wants to continue; the app hangs up on it. C abandons model-driven decision-making for a hardcoded route, which is the documented anti-pattern, not a repair.

</details>

### Q d1-01-q04
*Scenario: Customer Support Resolution Agent*

**Stem:**To hit the 80% first-contact-resolution target more predictably, a teammate proposes classifying each incoming ticket in application code, then programmatically executing a fixed `get_customer` → `lookup_order` → `process_refund` sequence, calling Claude only to word the final reply. What is the key architectural cost of this design?
- A) Nothing significant is lost, provided an iteration cap is added as a safety net around the fixed sequence
- B) The system is no longer agentic — hardcoded routing, not model reasoning over accumulated results, chooses each next action
- C) It violates the SDK requirement that every tool invocation must originate from a `stop_reason` of `"tool_use"` in a model response
- D) Tool results can no longer be appended to the conversation history once tools are called from application code

<details><summary>Show answer</summary>

**Answer:** B

**Explanation:** Model-driven decision-making over the updated conversation is the defining property of an agentic loop; a pre-configured decision tree handles only the cases its author anticipated, which is precisely what caps first-contact resolution on messy real tickets. A is irrelevant reassurance — a cap is a runaway fail-safe, not a substitute for adaptive reasoning. C invents a nonexistent rule; applications are free to call their own functions, it just isn't agentic. D is false mechanically — nothing stops you from appending results to history; the problem is the model no longer decides what happens next.

</details>

### Q d1-01-q05
*Scenario: Multi-Agent Research System*

**Stem:**A bug once caused your research coordinator to loop indefinitely, and the postmortem asks what role a maximum-iteration limit should play going forward. The team is split between "make it the stop mechanism" and "delete it entirely." What is the correct position?
- A) Keep `stop_reason: "end_turn"` as the loop's control mechanism, with a generous iteration cap purely as a fail-safe
- B) Tune the cap to the typical number of iterations a research task needs, so it doubles as the primary termination signal
- C) Keep the cap but add a backup check that scans the model's text for completion phrases before the cap is reached
- D) Remove the cap entirely, since a correctly implemented loop always receives `"end_turn"` eventually

<details><summary>Show answer</summary>

**Answer:** A

**Explanation:** The documented position is exactly this split role: `end_turn` drives control flow, while a hard cap is acceptable only as a fail-safe against runaway loops — never the primary stop. B converts the fail-safe into the control mechanism, the named anti-pattern, and would truncate legitimately long investigations. C layers on a second anti-pattern, parsing natural-language text for termination. D is too absolute: bugs, adversarial inputs, and pathological states are why the fail-safe exists, as this team's own postmortem demonstrates.

</details>


---

## d1-02 — Multi-Agent Orchestration
*Task statement: "1.2 Orchestrate multi-agent systems with coordinator-subagent patterns"*

## Lesson

When one agent cannot hold everything a task requires, the standard architecture is hub-and-spoke: a single coordinator agent sits at the center and manages a set of specialized subagents. The coordinator does four jobs — it decomposes the task, delegates pieces to subagents, aggregates their results, and evaluates the synthesis for gaps so it can re-delegate and re-synthesize. That last step, the iterative refinement loop, is what separates a robust orchestrator from a one-shot fan-out.

The critical structural rule is that *all* inter-subagent communication routes through the coordinator. Subagents never talk peer-to-peer. Centralizing communication gives you observability (every hand-off is visible at the hub) and a single place to implement error handling and routing. Equally central: each subagent runs with isolated context. A spawned subagent does not inherit the coordinator's conversation history — it starts with its own system prompt plus whatever the coordinator explicitly passes in the invocation. This isolation is a feature, not a limitation: it keeps the coordinator's context lean and keeps each specialist focused on its own slice.

The exam's favorite failure mode here is overly narrow task decomposition. Every subagent can report success while the merged output has major coverage holes, because the coordinator scoped the subtasks too tightly in the first place. When a question describes "all subagents succeeded but the final report is incomplete," the root cause is upstream in the decomposition — not in the subagents. The coordinator should also select subagents dynamically based on query complexity rather than always invoking the full roster, and when one subagent fails partway, retry only that subagent — its siblings may already have produced side effects you must not repeat.

## Key facts

- Hub-and-spoke topology: the coordinator manages all inter-subagent communication, error handling, and routing; subagents do not communicate peer-to-peer.
- Subagents have isolated context — they do not inherit the coordinator's conversation history.
- Coordinator responsibilities: task decomposition, delegation, result aggregation, and dynamic subagent selection based on query complexity.
- Iterative refinement loop: evaluate the synthesized result for gaps, re-delegate targeted subtasks, re-synthesize until coverage is sufficient.
- Overly narrow task decomposition is the signature risk: every subagent succeeds individually while the aggregate output has incomplete coverage.
- Routing all subagent communication through the coordinator provides observability and a single point of error handling.
- Context isolation prevents attention dilution — a subagent doing one focused job is not distracted by dozens of turns of unrelated coordinator history.
- When one subagent fails mid-workflow, retry only the failed subagent; successful siblings may already have committed side effects.

## Exam traps

- Options letting subagents message each other directly are wrong — in the tested coordinator-subagent pattern, everything routes through the hub.
- "The subagents underperformed" as the diagnosis when every subagent reported success but coverage is incomplete — the correct root cause is the coordinator's overly narrow decomposition.
- Blanket retry of all subagents after one failure — wrong because completed subagents may have side effects; the graded answer is a targeted retry of only the failed one.
- Assuming a subagent can see the coordinator's earlier conversation "because it was spawned from it" — context is isolated and only explicitly passed information is available.

### Practice Questions — Multi-Agent Orchestration

### Q d1-02-q01
*Scenario: Multi-Agent Research System*

**Stem:**Your coordinator fanned a market-research request out to four subagents. Every subagent reported success and returned well-formed findings, yet the synthesized report omits two competitor segments the client explicitly asked about. Where is the root cause?
- A) The subagents underperformed on their assigned slices and should each be upgraded to a more capable model with stronger reasoning
- B) The coordinator decomposed the task too narrowly, so no subtask covered those segments
- C) The synthesis prompt was too brief for the model to merge four result sets correctly
- D) The subagents could not fill each other's gaps because they lack a peer-to-peer channel

<details><summary>Show answer</summary>

**Answer:** B

**Explanation:** This is the signature failure mode: overly narrow task decomposition lets every subagent succeed on its slice while the aggregate has coverage holes — the defect is upstream in how the coordinator scoped the subtasks. A blames execution when every subtask verifiably succeeded at what it was asked. C points at synthesis, but you cannot synthesize findings that no subtask was assigned to gather. D proposes peer-to-peer communication, which the tested hub-and-spoke pattern explicitly forbids — and gap-filling is the coordinator's job via its refinement loop, not the subagents'.

</details>

### Q d1-02-q02
*Scenario: Customer Support Resolution Agent*

**Stem:**Your support coordinator verified a customer's identity with `get_customer` early in the conversation, then spawned a billing-investigation subagent. The subagent immediately tries to re-verify the customer because it has no idea who the customer is. Why?
- A) A bug in the Task tool is preventing the SDK's shared-memory layer from replicating to the subagent
- B) The subagent's system prompt is overriding and masking the conversation history it automatically inherited from the coordinator at spawn
- C) The session was not resumed with `--resume`, so verification state was lost between turns
- D) Subagents run with isolated context and never inherit the coordinator's conversation history

<details><summary>Show answer</summary>

**Answer:** D

**Explanation:** Context isolation is a core structural property, not a malfunction: a spawned subagent starts from its own system prompt plus whatever the coordinator explicitly writes into the Task prompt, so unpassed facts simply do not exist for it. A imagines a shared-memory layer that the architecture deliberately does not have. B presumes history was inherited and then suppressed, but no inheritance ever happens. C drags in session-resumption machinery that is irrelevant to a live spawn within one workflow.

</details>

### Q d1-02-q03
*Scenario: Multi-Agent Research System*

**Stem:**Your coordinator launched four parallel search subagents; three completed and wrote their findings into the shared results store, while the fourth failed on a network timeout. What is the correct recovery strategy?
- A) Retry only the failed subagent — its successful siblings have already committed results that must not be duplicated
- B) Re-run all four subagents so the result set is regenerated under identical conditions
- C) Have one of the successful subagents pick up the failed subagent's query and message it the results directly
- D) Restart the entire workflow from task decomposition to guarantee a clean state

<details><summary>Show answer</summary>

**Answer:** A

**Explanation:** The tested recovery pattern is a targeted retry: the failure was isolated to one subagent, and the completed siblings have already produced side effects (writes to the results store) that a blanket re-run would repeat. B is the documented blanket-retry mistake — it duplicates committed work and side effects for no reliability gain. C violates hub-and-spoke by having subagents communicate peer-to-peer instead of routing through the coordinator. D throws away three valid results and re-executes their side effects, an even broader version of B's error.

</details>

### Q d1-02-q04
*Scenario: Customer Support Resolution Agent*

**Stem:**To shave latency off multi-step support cases, an engineer proposes letting the order-lookup subagent forward its findings straight to the refund subagent instead of returning them to the coordinator first. Why does the tested coordinator-subagent architecture reject this?
- A) The change is acceptable as long as every direct hand-off is also written to an audit log for later review
- B) Direct hand-offs are safe for read-only data like order lookups, and only tools with side effects must route through the hub
- C) All inter-subagent communication must route through the coordinator — peer-to-peer hand-offs bypass the hub
- D) Subagents already share the coordinator's memory, so forwarding results explicitly is redundant

<details><summary>Show answer</summary>

**Answer:** C

**Explanation:** Hub-and-spoke centralizes every hand-off at the coordinator precisely so each transfer is observable and errors are handled in one place; a peer-to-peer shortcut creates an invisible, unmanaged edge in the workflow. A concedes the violation and patches it with logging — an audit trail records the bypass but restores neither centralized error handling nor routing control. B invents a read-only exemption that the pattern does not have; observability applies to all hand-offs. D is factually wrong: subagents have isolated context and no shared memory at all.

</details>

### Q d1-02-q05
*Scenario: Multi-Agent Research System*

**Stem:**Your coordinator invokes its full roster of five subagents for every query — even one-line factual lookups — driving costs up, and separately, finished reports sometimes ship with coverage gaps nobody catches. Which pair of coordinator changes matches the tested orchestration pattern?
- A) Cap the roster at a flat three subagents for every query regardless of its complexity, and route every finished report to a human reviewer for gap detection
- B) Select subagents dynamically by query complexity, and add a refinement loop that re-delegates subtasks when synthesis shows gaps
- C) Let the synthesis subagent query the search subagents directly whenever it notices missing material
- D) Keep the fixed five-subagent pipeline for predictability but add an iteration cap so refinement cannot run away

<details><summary>Show answer</summary>

**Answer:** B

**Explanation:** These are the two named coordinator responsibilities that this system is missing: dynamic subagent selection by query complexity (stop paying for the full roster on trivial queries) and the iterative evaluate-gaps/re-delegate/re-synthesize loop (catch incomplete coverage before shipping). A substitutes an arbitrary cap for complexity-based selection and outsources gap-catching to humans instead of the coordinator's own refinement loop. C fixes gaps by breaking hub-and-spoke with peer-to-peer subagent traffic. D keeps the wasteful fixed fan-out and adds a cap that addresses neither cost nor coverage.

</details>


---

## d1-03 — Subagent Invocation & Context Passing
*Task statement: "1.3 Configure subagent invocation, context passing, and spawning"*

## Lesson

In the Agent SDK, subagents are spawned through the Task tool. That single mechanical fact produces a classic exam gotcha: the coordinator's `allowedTools` list must include "Task", or the coordinator simply cannot delegate at all. When a question says "the coordinator never spawns any subagents," check the tool configuration before anything else.

Each subagent type is described by an `AgentDefinition`, which carries its description, its system prompt, and its tool restrictions. The description matters because it is how the coordinator decides which subagent fits a given subtask; the tool restrictions matter because a narrowly scoped subagent makes better decisions than one with every tool available.

Context passing is entirely explicit. A subagent receives no automatic inheritance of the coordinator's history and there is no shared memory between agents — whatever the subagent needs to know must be written into the prompt of the Task invocation. When passing research material or findings between agents, use structured data formats that separate content from metadata (source URLs, document names, page numbers) so attribution survives the hand-off; dumping raw prose destroys provenance. When writing the delegation prompt itself, specify goals and quality criteria rather than step-by-step procedures — the subagent is a reasoning agent, and prescriptive checklists reproduce the coordinator's blind spots.

Two more mechanics round out the topic. To run subagents in parallel, the coordinator emits multiple Task tool calls in a single response — they execute concurrently, cutting latency for independent subtasks. And for exploring divergent approaches from a shared starting point, use fork-based session management: compute an expensive analysis baseline once, then fork the session so each alternative is explored independently without re-doing the shared work.

## Key facts

- Subagents are spawned via the Task tool; the coordinator's `allowedTools` must include "Task" or delegation is impossible.
- Subagent context must be explicitly passed in the invocation prompt — there is no automatic inheritance of coordinator history and no shared memory.
- `AgentDefinition` configures each subagent type: description, system prompt, and per-subagent tool restrictions.
- Parallel subagents are spawned by issuing multiple Task tool calls in a single coordinator response.
- Coordinator delegation prompts should specify goals plus quality criteria, not step-by-step procedures.
- Use structured data formats that separate content from metadata (source URLs, document names, page numbers) so attribution survives multi-agent hand-offs.
- Fork-based session management lets you explore divergent approaches from a shared, already-computed baseline instead of recomputing it per branch.

## Exam traps

- "Coordinator can't delegate" scenarios where the answer is a missing "Task" entry in `allowedTools` — distractors point at prompts, model choice, or subagent definitions.
- Options assuming a subagent automatically sees the coordinator's conversation or a shared memory store — all context transfer is explicit via the prompt.
- Delegation prompts written as rigid step-by-step procedures presented as best practice — the graded answer specifies goals and quality criteria.
- Passing findings between agents as unstructured prose when citations must survive — the correct pattern separates content from source metadata in a structured format.

### Practice Questions — Subagent Invocation & Context Passing

### Q d1-03-q01
*Scenario: Multi-Agent Research System*

**Stem:**You've built a research coordinator whose system prompt clearly instructs it to delegate searching, analysis, and synthesis to its defined subagents. In every test run it attempts the entire job itself and never spawns a single subagent. What should you check first?
- A) Whether the delegation instruction is emphatic enough — it may need to be repeated at the end of the system prompt
- B) Whether the subagents' `AgentDefinition` descriptions are too short for the coordinator to match tasks against
- C) Whether the coordinator's model is capable enough to handle orchestration, or needs upgrading
- D) Whether "Task" is present in the coordinator's `allowedTools` — without it, the coordinator cannot spawn subagents no matter what its prompt says

<details><summary>Show answer</summary>

**Answer:** D

**Explanation:** Subagents are spawned via the Task tool, so a coordinator whose `allowedTools` omits "Task" is mechanically incapable of delegating — the classic first check when a coordinator never spawns anything. A is the wrong layer: no prompt emphasis can invoke a tool the coordinator isn't allowed to call. B would explain choosing the *wrong* subagent, not a total absence of spawning. C reaches for a model upgrade when the symptom pattern (zero delegation despite clear instructions) points squarely at tool configuration.

</details>

### Q d1-03-q02
*Scenario: Developer Productivity with Claude*

**Stem:**Your productivity coordinator spent several turns establishing the team's testing conventions, then spawned a subagent with the prompt: "Write tests for the parser module following the conventions we discussed." The subagent produced tests in a completely different style. What went wrong?
- A) The subagent's tool restrictions prevented it from reading the coordinator's conversation history
- B) The coordinator should have used `fork_session` instead of the Task tool, so the subagent branched off a session that already contained the conventions
- C) "The conventions we discussed" refers to context the subagent cannot see — the conventions must be written into the Task prompt
- D) The subagent's context window was too small to hold both the conventions and the parser module

<details><summary>Show answer</summary>

**Answer:** C

**Explanation:** There is no automatic inheritance of coordinator history and no shared memory; a delegation prompt that points at "what we discussed" points at nothing, so the actual conventions must be spelled out in the invocation prompt. A implies history access is a permission that tool restrictions gate — no such access exists to restrict. B misapplies forking, which is a session-management mechanism for exploring divergent approaches from a baseline, not the standard way to hand context to a Task-spawned subagent. D invents a capacity problem, but the conventions never reached the subagent at any size.

</details>

### Q d1-03-q03
*Scenario: Multi-Agent Research System*

**Stem:**Your search subagents return their findings to the coordinator as flowing prose summaries. The final reports keep shipping with missing or mismatched source URLs, and the report subagent sometimes attributes claims to the wrong paper. What is the correct fix?
- A) Strengthen the synthesis subagent's prompt with instructions to be more careful and double-check every citation
- B) Have subagents return findings in a structured format with separate fields for content and source metadata
- C) Give the report subagent web access so it can re-locate the original source for each claim it cites
- D) Have the coordinator re-fetch every referenced page and rebuild the citation list itself before synthesis

<details><summary>Show answer</summary>

**Answer:** B

**Explanation:** Dumping findings as raw prose destroys provenance; the tested pattern is a structured data format that keeps content and source metadata in separate fields, so citations travel intact through every agent hand-off. A asks a downstream model to be careful with metadata that the prose already lost — no diligence recovers information that wasn't passed. C bolts on re-discovery of sources the system already had, an expensive and error-prone patch. D turns the coordinator into a redundant crawler, re-doing the search subagents' work instead of fixing the hand-off format.

</details>

### Q d1-03-q04
*Scenario: Developer Productivity with Claude*

**Stem:**Your coordinator must audit four independent microservices for outdated dependencies. It currently spawns one audit subagent, waits for it to finish, then spawns the next, taking nearly an hour end to end. How should the coordinator cut the latency?
- A) Emit all four Task tool calls in a single response, so the four audit subagents execute concurrently
- B) Merge the work into one subagent that audits all four services in sequence, eliminating spawn overhead
- C) Use `fork_session` to branch four copies of the coordinator's session, one per service
- D) Run four separate coordinator processes, each owning one service's audit pipeline

<details><summary>Show answer</summary>

**Answer:** A

**Explanation:** Parallel subagents are spawned by issuing multiple Task tool calls in one coordinator response — the SDK executes them concurrently, which is exactly the latency fix for independent subtasks. B removes what little overhead spawning has but keeps everything serial, so the hour barely shrinks. C misuses fork-based session management, which exists for exploring divergent approaches from a shared baseline, not for dispatching parallel work. D achieves parallelism by multiplying infrastructure — four coordinators to operate and aggregate across — when a one-line change to how Tasks are emitted does the same job.

</details>

### Q d1-03-q05
*Scenario: Multi-Agent Research System*

**Stem:**Your coordinator's delegation prompts are meticulous twenty-step procedures for each research subagent. The subagents follow them faithfully — and consistently miss relevant findings that fall outside the scripted steps. How should the delegation prompts be rewritten?
- A) Expand the procedures with more steps covering the categories of findings that were missed last time
- B) Split each subtask across more subagents so each one's procedure is shorter and easier to follow
- C) Add a compliance-checking subagent that verifies each procedure was executed step by step
- D) Specify the goal and the quality criteria for a complete result, and let each subagent reason its own way there

<details><summary>Show answer</summary>

**Answer:** D

**Explanation:** The tested guidance is that delegation prompts specify goals plus quality criteria, not step-by-step procedures — a subagent is a reasoning agent, and prescriptive checklists reproduce the coordinator's blind spots, which is exactly the observed failure. A is an arms race: every expansion covers last time's misses while creating next time's, because the script's author still can't anticipate everything. B shortens each script without removing the fundamental problem that scripts bound what subagents will look at. C verifies compliance with the procedure — the subagents already comply; the procedure itself is the defect.

</details>


---

## d1-04 — Workflow Enforcement & Handoffs
*Task statement: "1.4 Implement multi-step workflows with enforcement and handoff patterns"*

## Lesson

Multi-step workflows raise one question the exam returns to constantly: when a step ordering *must* hold, do you enforce it with a prompt or with code? Prompts are probabilistic. Even an emphatic system-prompt instruction like "always verify the customer before processing a refund" carries a non-zero failure rate — production agents have been observed skipping the verification call in a measurable fraction of runs. For style, tone, or formatting, that failure rate is tolerable. For financial operations, security, or compliance, it is not. Deterministic compliance requires programmatic enforcement: hooks and prerequisite gates that physically block a downstream tool call until its prerequisites have completed. The canonical example is blocking `process_refund` until `get_customer` has run and identity is verified — the gate makes the ordering a guarantee rather than a strong suggestion.

The second half of this task statement is handoffs. When an agent escalates to a human, the human usually has no access to the transcript, so a raw dump or a cold start is useless. The tested pattern is a structured handoff protocol: a summary carrying the customer details (customer ID), the diagnosed root cause, the relevant amounts (e.g., refund amount), and a recommended action. The escalation should let the human pick up exactly where the agent stopped.

Finally, real requests often bundle several concerns in one message — a billing question, a shipping complaint, and a refund request together. The correct workflow decomposes the multi-concern request, investigates each concern (in parallel where independent), and then synthesizes one unified resolution. Answering only the first issue and ignoring the rest is a named failure pattern, and so is returning three disconnected answers instead of a coherent single reply.

## Key facts

- Programmatic enforcement (hooks, prerequisite gates) provides deterministic compliance; prompt-based guidance is probabilistic with a non-zero failure rate.
- Rules that must never break — identity verification before financial operations, compliance boundaries — belong in code, not in the prompt.
- Prerequisite gates block downstream tool calls until required steps complete, e.g., block `process_refund` until `get_customer` has verified the customer.
- Prompts remain appropriate for preferences: style, tone, and formatting, where occasional deviation causes no real harm.
- Structured handoff protocols for escalation carry customer details, root cause, and recommended actions so a human can act without transcript access.
- A complete handoff summary includes concrete fields such as customer ID, root cause, refund amount, and a recommendation.
- Multi-concern requests should be decomposed, investigated in parallel where independent, and synthesized into one unified resolution.

## Exam traps

- "Strengthen the prompt" (firmer wording, all-caps, more examples) offered where the scenario demands *guaranteed* compliance — the graded answer is a hook or prerequisite gate.
- Escalation options that hand the human a raw transcript, or nothing at all, instead of a structured summary with customer ID, root cause, and recommended action.
- Workflows that answer only the first issue in a multi-issue message, or return disjointed per-issue replies instead of a synthesized unified resolution.
- Treating "works in 99% of test runs" as sufficient for a financial or security rule — non-zero failure rates are the stated reason prompts alone fail this requirement.

### Practice Questions — Workflow Enforcement & Handoffs

### Q d1-04-q01
*Scenario: Customer Support Resolution Agent*

**Stem:**Compliance requires that no refund is ever processed without prior identity verification. Your system prompt states this emphatically, and the rule holds in 99.5% of test runs — but an audit flags the failures as unacceptable. What is the correct remediation?
- A) Add a prerequisite gate that programmatically blocks `process_refund` from executing until `get_customer` has run and identity is verified
- B) Rewrite the rule in capital letters and add few-shot examples of correct verify-then-refund sequences
- C) Lower the temperature so the model follows its instructions more consistently
- D) Add a nightly reconciliation job that audits refunds and flags any processed without verification

<details><summary>Show answer</summary>

**Answer:** A

**Explanation:** Deterministic compliance requires programmatic enforcement: a prerequisite gate physically prevents the downstream call until verification completes, converting a strong suggestion into a guarantee. B strengthens the prompt, but prompt compliance is probabilistic — the failure rate shrinks and never reaches zero, which is what the audit rejects. C adjusts sampling, another probabilistic knob that cannot produce a guarantee. D detects violations after money has already moved; the compliance requirement is prevention, not after-the-fact discovery.

</details>

### Q d1-04-q02
*Scenario: Customer Support Resolution Agent*

**Stem:**Human agents receiving escalations from your support agent rate them "unactionable" — they have no access to the agent's transcript and can't reconstruct what happened. What should the `escalate_to_human` payload contain?
- A) The complete conversation transcript, so the human has every detail the agent had
- B) A structured summary with the customer ID, the diagnosed root cause, the relevant refund amount, and a recommended action
- C) The session identifier, so the human can pull up the conversation in the admin console when needed
- D) A prioritization score and a templated apology the human can send while investigating from scratch

<details><summary>Show answer</summary>

**Answer:** B

**Explanation:** The tested handoff protocol is a structured summary carrying concrete fields — customer ID, root cause, refund amount, recommendation — so the human can act immediately without transcript access, picking up exactly where the agent stopped. A dumps raw material and forces the human to redo the agent's diagnosis; a transcript is not a handoff. C hands over a pointer to a transcript the scenario says humans can't or won't dig through, which is a cold start with extra steps. D prioritizes and placates but transfers none of the diagnostic substance the human needs.

</details>

### Q d1-04-q03
*Scenario: Customer Support Resolution Agent*

**Stem:**A customer writes one message containing three issues: a duplicate charge, a damaged item from a recent order, and a request to pause their subscription. Your agent resolves the duplicate charge thoroughly and never mentions the other two. What workflow pattern should the agent follow instead?
- A) Reply to the duplicate charge first and ask the customer to resubmit the other issues as separate tickets
- B) Handle the three issues strictly in sequence, sending the customer a separate reply as each one closes
- C) Decompose the message into its three concerns, investigate them in parallel where independent, and synthesize a single unified resolution covering all three
- D) Route any message containing multiple issues directly to a human agent, since multi-concern requests exceed single-agent scope

<details><summary>Show answer</summary>

**Answer:** C

**Explanation:** The tested pattern for multi-concern requests is decompose, investigate in parallel where the concerns are independent, then synthesize one coherent resolution — answering only the first issue is a named failure mode. A pushes the decomposition work onto the customer, hurting first-contact resolution. B fixes the coverage problem but produces the other named failure: disjointed per-issue replies instead of a unified response. D escalates work the agent is fully capable of, abandoning the resolution target instead of applying the correct decomposition pattern.

</details>

### Q d1-04-q04
*Scenario: Customer Support Resolution Agent*

**Stem:**Your team is deciding which support-agent behaviors need programmatic enforcement (hooks or prerequisite gates) versus system-prompt guidance. Which of the following belongs in code rather than the prompt?
- A) Opening each reply with a warm, personalized greeting
- B) Formatting all monetary amounts with the currency symbol and two decimal places
- C) Apologizing whenever a shipment has been delayed
- D) Never executing a refund before the customer's identity has been verified

<details><summary>Show answer</summary>

**Answer:** D

**Explanation:** Verification-before-refund is a financial compliance rule that must hold on every execution — prompts carry a non-zero failure rate, so deterministic ordering belongs in a prerequisite gate in code. A and C are tone and courtesy preferences where an occasional lapse causes no real harm, exactly the category prompts are appropriate for. B is a formatting convention — mildly annoying when violated, never dangerous — so it also stays in the prompt rather than justifying enforcement machinery.

</details>

### Q d1-04-q05
*Scenario: Customer Support Resolution Agent*

**Stem:**After prerequisite gates fixed your refund-verification failures, an engineer proposes migrating every behavioral rule — greeting tone, apology phrasing, list formatting — into hooks as well, "so everything is equally reliable." How should you respond?
- A) Agree — moving all rules into hooks maximizes reliability, and reliability should be uniform across the agent
- B) Decline, because hooks are themselves probabilistic and therefore no more reliable than well-written prompt instructions
- C) Decline — reserve hooks for rules that must never break, and keep stylistic preferences in the prompt
- D) Agree, but only after the next model upgrade, when the gates themselves can be safely replaced by stronger prompt wording

<details><summary>Show answer</summary>

**Answer:** C

**Explanation:** The tested design judgment is matching the mechanism to the stakes: deterministic enforcement is reserved for compliance-critical invariants, while style, tone, and formatting are exactly the cases where probabilistic prompt guidance is appropriate — hard-coding every stylistic preference is over-engineering that buys nothing. A treats uniformity as a virtue when the framework explicitly distinguishes rule categories by consequence — enforcement strength should match the consequence of a violation. B declines for a false reason: hooks are deterministic code that runs on every execution, and that guarantee is exactly what distinguishes them from probabilistic prompt compliance. D has it backwards: no model upgrade makes prompts deterministic, so gates on financial rules should never be traded back for prompt wording.

</details>


---

## d1-05 — Agent SDK Hooks
*Task statement: "1.5 Apply Agent SDK hooks for tool call interception and data normalization"*

## Lesson

Hooks are code that the Agent SDK runs automatically around tool calls, and they exist to do what prompts cannot: give deterministic guarantees. A prompt instruction is probabilistic — it holds most of the time. A hook is ordinary code that executes on every matching tool call, every time, regardless of what the model decides. The exam's shorthand: hooks give deterministic guarantees, prompts give probabilistic compliance. Whenever a scenario says a behavior is "required," "guaranteed," or "cannot be left to model discretion," the answer involves a hook.

Two hook roles are tested. Interception hooks run *before* a tool executes and can block or redirect the call to enforce compliance rules. The canonical example: compliance requires that refunds over $500 always go to a human. An interception hook inspects the `process_refund` arguments, blocks any call whose amount exceeds $500, and redirects the flow to human escalation. No prompt wording achieves that with certainty; the hook does, because it is code standing between the model's request and the tool's execution.

`PostToolUse` hooks run *after* a tool returns and transform or normalize the result before the model ever sees it. The canonical example is data normalization: three backend systems return timestamps as Unix epochs, ISO 8601 strings, and numeric status codes in incompatible conventions. Rather than making the model reconcile formats on every turn — burning reasoning tokens and inviting subtle conversion mistakes — a `PostToolUse` hook normalizes everything to one canonical format in cheap deterministic code. The model receives clean, consistent data and spends its capacity on the actual task.

The design instinct to internalize: put judgment in the model and invariants in hooks. If a rule must hold on every execution, it belongs in code that runs on every execution.

## Key facts

- Hooks provide deterministic guarantees; prompts provide only probabilistic compliance — the central distinction this task statement tests.
- Interception hooks run before a tool call executes and can block or redirect it to enforce compliance rules.
- Canonical interception example: block any refund over $500 and redirect to human escalation, guaranteed regardless of the prompt.
- `PostToolUse` hooks transform or normalize tool results before the model sees them.
- Canonical normalization example: reconciling Unix timestamps, ISO 8601 dates, and numeric status codes from different backends into one consistent format.
- Normalizing in a hook uses cheap deterministic code instead of model reasoning, saving tokens and preventing conversion errors.
- Rule of thumb: "guaranteed / required / must never happen" → hook; "preferred / usually / stylistic" → prompt.

## Exam traps

- When the stem says compliance must be *guaranteed*, distractors offer stronger prompt wording, few-shot examples, or confidence thresholds — all probabilistic; the answer is a hook.
- Options that normalize inconsistent data formats via prompt instructions ("always convert dates to ISO 8601") instead of a `PostToolUse` hook — probabilistic and token-wasteful.
- Confusing hook timing: interception/blocking happens before tool execution; result transformation happens in `PostToolUse` after the tool returns.
- Believing a 99%-reliable prompt can be tuned to 100% — the exam treats any non-zero failure rate as unacceptable for financial or security rules.

### Practice Questions — Agent SDK Hooks

### Q d1-05-q01
*Scenario: Customer Support Resolution Agent*

**Stem:**A new compliance policy states that any refund over $500 must be handled by a human — no exceptions, ever. Your agent has `process_refund` and `escalate_to_human` tools. How do you implement the policy?
- A) Add a prominent system-prompt rule with worked examples showing refunds over $500 being escalated
- B) Add an interception hook that blocks any `process_refund` call over $500 before execution and redirects to `escalate_to_human`
- C) Add a `PostToolUse` hook that detects refunds over $500 after `process_refund` returns and automatically issues a compensating reversal transaction
- D) Prompt the model to rate its confidence before large refunds and escalate whenever confidence falls below a threshold

<details><summary>Show answer</summary>

**Answer:** B

**Explanation:** "No exceptions, ever" demands a deterministic guarantee, and only code standing between the model's request and the tool's execution provides one — the interception hook blocks the over-limit call every single time regardless of what the model decides. A is probabilistic; prompt rules hold most of the time, and "most of the time" fails this policy. C has the timing wrong: `PostToolUse` runs after the tool executes, so the prohibited refund has already been paid out. D wraps a probabilistic mechanism in another probabilistic mechanism — self-assessed confidence guarantees nothing.

</details>

### Q d1-05-q02
*Scenario: Customer Support Resolution Agent*

**Stem:**Your support agent queries three backend systems that return timestamps in three conventions — Unix epochs, ISO 8601 strings, and a legacy MM/DD/YYYY format. The agent occasionally miscompares dates when reasoning across systems, producing wrong "order shipped before payment" conclusions. What is the recommended fix?
- A) Add a system-prompt instruction: "Always convert all timestamps to ISO 8601 before comparing them"
- B) Add an interception hook that rewrites each tool's input arguments so the backends return consistent formats
- C) Provide few-shot examples in the prompt demonstrating correct conversions between the three formats
- D) Add a `PostToolUse` hook that normalizes every timestamp to one canonical format before the model ever sees the results

<details><summary>Show answer</summary>

**Answer:** D

**Explanation:** This is the canonical `PostToolUse` use case: transform tool results in cheap deterministic code after the tool returns, so the model receives clean, consistent data and spends its reasoning on the actual task instead of format reconciliation. A pushes the conversion into probabilistic model reasoning on every turn — token-wasteful and the source of exactly these subtle errors. B has the timing and target wrong: interception operates on the call before execution, and rewriting inputs cannot change what format a backend replies in. C is another probabilistic prompt-layer variant of A; examples reduce errors but cannot eliminate them.

</details>

### Q d1-05-q03
*Scenario: Customer Support Resolution Agent*

**Stem:**In load testing, your prompt rule "never reveal internal case notes to the customer" failed in 3 out of 10,000 conversations. The team lead proposes iterating on the prompt wording until the failure count reaches zero. What should you tell them?
- A) Prompt compliance cannot be tuned to zero — move the rule into a hook that strips internal notes before they reach the customer
- B) Add few-shot examples of correct refusals to the prompt, then keep re-running the load test until a complete run shows zero failures anywhere
- C) Accept the 0.03% rate, since it is far below the error tolerance of a typical human support team
- D) Set the temperature to 0 so the model's behavior becomes deterministic and the rule always holds

<details><summary>Show answer</summary>

**Answer:** A

**Explanation:** The exam's shorthand is hooks give deterministic guarantees, prompts give probabilistic compliance — any non-zero failure rate on a confidentiality rule means the mechanism is wrong, not the wording, so the rule belongs in code that runs on every execution. B chases zero observed failures, but a clean test run only means the failures didn't sample this time. C accepts leakage on a "must never happen" rule; the framework treats non-zero rates as unacceptable for compliance boundaries. D misunderstands temperature: greedy sampling still varies with context and provides no behavioral guarantee.

</details>

### Q d1-05-q04
*Scenario: Customer Support Resolution Agent*

**Stem:**You have two requirements: (1) refund attempts against closed accounts must be stopped before any money moves, and (2) the numeric status codes returned by `lookup_order` should reach the model as human-readable labels. Which hook types implement each?
- A) `PostToolUse` hooks for both — one validates the refund after it runs, the other relabels statuses
- B) Interception hooks for both — one blocks the refund, the other rewrites `lookup_order`'s arguments
- C) An interception hook for (1), which blocks the call pre-execution; a `PostToolUse` hook for (2), which transforms the results
- D) A `PostToolUse` hook for (1) that validates each refund after it runs, and an interception hook for (2) that rewrites the arguments of every `lookup_order` call

<details><summary>Show answer</summary>

**Answer:** C

**Explanation:** The two hook roles divide exactly along the execution timeline: interception hooks run before a tool executes and can block or redirect it (right for stopping the refund pre-execution), while `PostToolUse` hooks transform results after the tool returns and before the model sees them (right for relabeling status codes). A fails requirement (1): validating after execution means the refund already went out. B fails requirement (2): rewriting the call's arguments cannot change the format of the response that comes back. D reverses both mappings, blocking nothing and transforming nothing at the right moment.

</details>

### Q d1-05-q05
*Scenario: Customer Support Resolution Agent*

**Stem:**Reviewing your `PostToolUse` normalization hook, a senior engineer argues for deleting it: "The model is smart enough to reconcile the formats itself, and the hook is one more piece of code to maintain." What is the strongest counterargument?
- A) Normalization is a mechanical invariant — deterministic code handles it reliably, while in-model reconciliation costs tokens every turn
- B) Current models cannot reliably perform any date or numeric format conversion whatsoever, so a deterministic hook is the only mechanism that could possibly work
- C) Prompt-driven format conversion is unsupported by the Agent SDK and may break on future releases
- D) The model could handle it, but only if temperature is pinned to 0 for every request in the session

<details><summary>Show answer</summary>

**Answer:** A

**Explanation:** The design principle is put judgment in the model and invariants in hooks: normalization is a mechanical invariant, so doing it in deterministic code saves tokens on every single turn and eliminates the class of subtle conversion mistakes that probabilistic reasoning occasionally makes. B overclaims — models usually convert formats correctly, which is exactly why "usually" is the problem for an invariant. C invents an SDK restriction that does not exist; the argument is economic and reliability-based, not one of support. D is false: temperature 0 does not make model behavior a guarantee, so it rescues neither position.

</details>


---

## d1-06 — Task Decomposition Strategies
*Task statement: "1.6 Design task decomposition strategies for complex workflows"*

## Lesson

Complex workflows get decomposed in one of two ways, and the exam tests whether you can pick the right one for a given scenario. The first is the fixed sequential pipeline, also called prompt chaining: you already know the steps, so you hard-code the sequence and run them in order. A multi-aspect code review is the standard example — analyze each file individually in its own pass, then run a separate cross-file integration pass that looks only at how the pieces connect. Because the sequence is fixed in your orchestration code, no step can be skipped or reordered, which is exactly what you want when the workflow is predictable and every aspect must provably be covered.

The second is dynamic adaptive decomposition: the workflow cannot be scripted in advance because each step's findings determine what to do next. Open-ended investigation is the standard example — "find all hidden dependencies in this legacy module" has no knowable step list up front. Here the agent builds an adaptive plan, generating new subtasks from what each completed step discovers: map the structure, identify what looks important, investigate it, and let those results spawn the next round of subtasks.

The selection rule is simple and directly tested: prompt chaining for predictable multi-aspect work where the steps are known (reviews, audits, fixed report formats); dynamic decomposition for open-ended investigation where the steps emerge from discoveries. Choosing wrong in either direction is a distractor pattern. Bolting an adaptive planner onto a workflow whose steps you could have listed on a napkin is over-engineering and sacrifices the guarantees of a fixed sequence; forcing a rigid pipeline onto genuine exploration blinds the agent to whatever the script's author didn't anticipate.

## Key facts

- Two tested strategies: fixed sequential pipelines (prompt chaining) versus dynamic adaptive decomposition.
- Prompt chaining hard-codes a known step sequence, guaranteeing every step runs in order and nothing is skipped.
- Canonical prompt-chaining example: analyze each file individually, then a separate cross-file integration pass.
- Dynamic adaptive decomposition generates new subtasks from what each step discovers, building the plan as it goes.
- Canonical adaptive example: open-ended investigation such as hunting hidden dependencies in a legacy codebase.
- Selection rule: prompt chaining for predictable multi-aspect reviews; dynamic decomposition for open-ended investigation.
- Decomposition quality drives outcome quality — subtasks scoped too narrowly produce incomplete coverage even when every subtask succeeds.

## Exam traps

- Picking dynamic adaptive decomposition for a workflow whose steps are fully known in advance — over-engineering; the graded answer is the fixed pipeline that guarantees sequence.
- Picking a fixed pipeline for genuinely open-ended investigation — the script can't anticipate what discovery will surface; the graded answer is adaptive decomposition.
- Single-prompt "do the whole review at once" options where the tested pattern is per-file passes plus a distinct integration pass.
- Blaming execution when coverage is incomplete — if every subtask succeeded but the result has holes, the decomposition itself was scoped wrong.

### Practice Questions — Task Decomposition Strategies

### Q d1-06-q01
*Scenario: Developer Productivity with Claude*

**Stem:**You're designing a nightly job in which your agent reviews every changed file for security, style, and performance issues, then checks how the changed pieces fit together. A teammate suggests giving the agent an adaptive planner that decides its own review steps each night. What architecture should you choose?
- A) The adaptive planner — flexibility means it can do everything a fixed sequence can and more
- B) A single comprehensive prompt asking the agent to review all changes for all aspects in one pass
- C) A fixed sequential pipeline: analyze each changed file individually, then run a separate cross-file integration pass
- D) One subagent per review aspect — security, style, and performance — with the subagents coordinating among themselves on which files each covers

<details><summary>Show answer</summary>

**Answer:** C

**Explanation:** This is the canonical prompt-chaining case: a predictable multi-aspect review whose steps can be listed in advance, where a hard-coded sequence provides the guarantee that every file and every pass provably runs. A is the named over-engineering trap — bolting an adaptive planner onto a fully knowable workflow sacrifices the fixed sequence's guarantees, and some night the planner will decide to skip something. B is the "do the whole review at once" distractor; the tested pattern separates per-file passes from a distinct integration pass. D adds peer-to-peer coordination between subagents, which the orchestration model routes through a coordinator, and still provides no sequence guarantee.

</details>

### Q d1-06-q02
*Scenario: Multi-Agent Research System*

**Stem:**Your research system is assigned: "Identify every undocumented integration and hidden dependency of this fifteen-year-old inventory platform." Nobody can enumerate the investigation steps in advance — each finding determines where to look next. Which decomposition strategy fits?
- A) A fixed pipeline enumerating every integration point the team already knows about as a scripted, repeatable sequence of checks
- B) Dynamic adaptive decomposition: generate each next round of subtasks from what the completed steps discover
- C) Prompt chaining: analyze each source file individually, then run a cross-file integration pass
- D) A single deep-dive prompt asking the model to list all hidden dependencies in one comprehensive response

<details><summary>Show answer</summary>

**Answer:** B

**Explanation:** Open-ended investigation is the canonical case for dynamic adaptive decomposition — the plan cannot be scripted because the step list only emerges from discoveries, so the agent must generate new subtasks from each finding. A can only check what its author anticipated, and the task is defined precisely by the dependencies nobody anticipated. C applies the right pattern to the wrong problem: per-file-then-integration chaining suits predictable multi-aspect reviews, not exploration whose targets are unknown. D asks for the entire investigation in one shot, with no mechanism for findings to direct further digging.

</details>

### Q d1-06-q03
*Scenario: Developer Productivity with Claude*

**Stem:**A new compliance mandate requires demonstrable proof that every file in each release received a security review. Your current adaptive review agent occasionally judges some files "low risk, no review needed" and skips them. How do you meet the mandate?
- A) Add a prompt instruction telling the adaptive agent that all files must be reviewed without exception
- B) Add a `PostToolUse` hook that logs which files the agent reviewed so skips are visible in the audit trail
- C) Raise the adaptive planner's subtask budget so it has capacity to cover every file
- D) Move to a fixed sequential pipeline whose orchestration code runs the security pass on every file

<details><summary>Show answer</summary>

**Answer:** D

**Explanation:** When every step must provably run, the guarantee comes from a fixed pipeline: the orchestration code owns the sequence, so coverage is a structural property rather than a model decision. A leaves the skip decision with the model — an instruction reduces skips but the mandate requires proof, and prompt compliance is probabilistic. B produces evidence of skips, not prevention of them; the audit would document the violations rather than eliminate them. C misreads the failure: the agent skips files by judgment, not because it ran out of budget, so more capacity changes nothing.

</details>

### Q d1-06-q04
*Scenario: Multi-Agent Research System*

**Stem:**Your research coordinator is midway through a scripted five-step pipeline analyzing a partner company's public filings when step two surfaces something the script never anticipated: most of the company's revenue flows through three subsidiaries the plan doesn't mention, and none of the remaining scripted steps examine subsidiaries at all. How should the coordinator proceed?
- A) Re-decompose mid-run: switch to dynamic adaptive decomposition, letting the subsidiary discovery generate the next round of subtasks
- B) Finish the remaining scripted steps exactly as written, then note the subsidiaries in an appendix as a candidate for a future follow-up engagement
- C) Restart the entire pipeline from step one with the same script so the run stays internally consistent
- D) Ask the synthesis subagent to infer the subsidiaries' role from the findings already collected during the final write-up

<details><summary>Show answer</summary>

**Answer:** A

**Explanation:** The discovery is the signal that this workflow is no longer predictable: the pre-scripted step list failed to anticipate where the substance actually lies, which is exactly when the plan must be generated from findings — dynamic adaptive decomposition, with the discovery spawning targeted new subtasks. B knowingly ships a report whose scripted scope misses most of the revenue picture; no later step ever looks at the subsidiaries. C re-runs the same blind script — repetition cannot add steps its author never wrote. D asks synthesis to conjure findings no subtask gathered; synthesis can only merge what was actually collected.

</details>

### Q d1-06-q05
*Scenario: Developer Productivity with Claude*

**Stem:**Your platform team runs two agent workflows: (a) a weekly dependency-upgrade check whose steps are identical every week, and (b) an investigation into a flaky integration test whose cause is completely unknown. To simplify the codebase, the team wants to standardize both on a single decomposition strategy. What do you advise?
- A) Standardize both workflows on dynamic adaptive decomposition — as the more flexible strategy, it can do everything a fixed pipeline does and more
- B) Standardize on a fixed pipeline — predictability and auditability matter more than flexibility
- C) Use adaptive decomposition for the weekly check and a fixed pipeline for the flaky-test investigation
- D) Don't standardize: prompt chaining for the predictable weekly check, dynamic adaptive decomposition for the open-ended investigation

<details><summary>Show answer</summary>

**Answer:** D

**Explanation:** The selection rule is directly tested: prompt chaining for predictable work whose steps are known, dynamic decomposition for open-ended investigation whose steps emerge from discoveries — these two workflows sit on opposite sides of the line, so a single strategy is the wrong goal. A trades away the fixed pipeline's skip-proof guarantees on the weekly check for flexibility it doesn't need. B blinds the flaky-test investigation to whatever the script's author didn't anticipate — which is the entire problem, since the cause is unknown. C assigns each strategy to exactly the wrong workflow.

</details>


---

## d1-07 — Session State, Resumption & Forking
*Task statement: "1.7 Manage session state, resumption, and forking"*

## Lesson

Agent sessions accumulate state — conversation history, tool results, discovered facts — and this task statement tests the three ways to manage it across work boundaries: resume, fork, or start fresh.

Resumption picks an existing session back up with its full context intact, via `--resume <session-name>`. It is the right call when the prior context is still mostly valid: the agent keeps everything it learned and continues without re-exploration. When resuming after changes, tell the agent explicitly which files or facts changed so it re-analyzes only those targets instead of trusting everything wholesale.

Forking, via `fork_session`, branches a new session off an existing one so you can explore divergent approaches from a shared baseline. The pattern: run one expensive shared analysis once, then fork the session per alternative — each branch inherits the baseline and diverges independently, and no branch pollutes the others. Comparing two migration strategies from one codebase analysis is the canonical use; re-computing the baseline per alternative is the wasteful distractor.

The third option is deliberately *not* resuming. Session state goes stale: a session's history is full of file reads, schemas, and tool results that were true when captured. If the underlying reality has changed — the codebase was refactored over the weekend — a resumed agent reasons confidently from outdated data, hallucinating line numbers and editing code that no longer exists. The tested judgment: when prior tool results are largely stale, prefer starting a fresh session seeded with a structured summary of the prior findings over resuming the cluttered session. The summary carries forward the durable conclusions; the fresh session re-reads reality as it is now. Choosing between "resume, fork, or fresh-with-summary" based on how valid the old context still is — that is the exam question.

## Key facts

- Sessions persist state — conversation history, tool results, findings — and can be resumed rather than rebuilt.
- Resumption uses `--resume <session-name>` and is appropriate when prior context remains mostly valid.
- When resuming after changes, explicitly identify what changed so the agent performs targeted re-analysis instead of trusting stale results.
- `fork_session` branches divergent explorations from a shared baseline, so expensive shared analysis is computed once and inherited by every branch.
- Forked branches are independent — exploring alternative approaches in parallel without cross-contamination or re-computing the baseline.
- Stale tool results are the key hazard of resumption: old file reads and schemas make the agent reason confidently about a reality that no longer exists.
- When prior tool results are largely stale, prefer a fresh session seeded with a structured summary of prior findings over resuming the old session.

## Exam traps

- Resuming a session whose tool results are stale because "the context is valuable" — the graded answer is a fresh session seeded with a structured summary of the findings.
- Re-running the expensive shared analysis for each alternative approach instead of computing it once and using `fork_session` to branch.
- Treating fork and resume as interchangeable: resume continues one timeline; fork creates divergent branches from a shared baseline.
- Assuming a resumed agent automatically detects that the environment changed — stale results are trusted unless you explicitly direct re-analysis or start fresh.

### Practice Questions — Session State, Resumption & Forking

### Q d1-07-q01
*Scenario: Developer Productivity with Claude*

**Stem:**Last week your agent session built a rich understanding of the payments codebase — dozens of file reads, schema dumps, and architectural conclusions. Over the weekend a major refactor restructured most of those modules. You now need the agent to continue feature work in that area. What do you do?
- A) Resume the old session with `--resume` — the accumulated context is too valuable to discard
- B) Start a fresh session seeded with a structured summary of the prior session's durable conclusions
- C) Fork the old session with `fork_session` so the original stays pristine while the branch absorbs the refactor
- D) Resume the old session and rely on the agent to notice discrepancies between its history and the current code

<details><summary>Show answer</summary>

**Answer:** B

**Explanation:** When prior tool results are largely stale, the tested judgment is fresh-with-summary: the structured summary carries forward the durable findings while the new session reads reality as it is now, instead of reasoning from file contents that no longer exist. A resumes a session whose history is full of pre-refactor reads — the agent will confidently hallucinate line numbers and edit vanished code. C forks the staleness into a new branch; forking shares a baseline, and this baseline is exactly what went bad. D assumes stale results announce themselves — a resumed agent trusts its history unless explicitly redirected.

</details>

### Q d1-07-q02
*Scenario: Multi-Agent Research System*

**Stem:**Your research agent spent four hours building a comprehensive analysis of a 2,000-document corpus. You now want to evaluate three fundamentally different report-synthesis strategies, each starting from that same completed analysis. How do you set this up?
- A) Launch three fresh sessions, each instructed to redo the corpus analysis before applying its assigned strategy
- B) Resume the original session and try the three strategies one after another in the same conversation
- C) Use `fork_session` to branch three sessions off the completed analysis, one per synthesis strategy
- D) Spawn three synthesis subagents that read the analysis directly out of the coordinator's memory

<details><summary>Show answer</summary>

**Answer:** C

**Explanation:** This is the canonical fork case: an expensive shared baseline computed once, then divergent approaches branched from it — each fork inherits the analysis and explores independently without polluting its siblings. A is the named wasteful distractor, re-computing four hours of analysis three times over. B runs the strategies in one timeline where each attempt contaminates the context the next one sees, making the comparison unfair. D relies on subagents reading coordinator memory, which does not exist — subagent context is isolated and explicitly passed, and this is a session-management problem besides.

</details>

### Q d1-07-q03
*Scenario: Developer Productivity with Claude*

**Stem:**Yesterday's agent session mapped your service's API layer in detail. Overnight, exactly one thing changed: the `billing` module was renamed to `invoicing`, with paths updated accordingly. The prior context is otherwise fully valid, and you want to continue today. What is the right approach?
- A) Resume with `--resume`, explicitly telling the agent about the rename so it re-analyzes the affected paths
- B) Resume with `--resume` and nothing more — the agent will notice the rename on its own the first time a file read fails at runtime
- C) Start a fresh session, since any change to the codebase invalidates a session's accumulated context
- D) Fork the session so the pre-rename and post-rename views of the codebase can coexist in separate branches

<details><summary>Show answer</summary>

**Answer:** A

**Explanation:** Resumption is right when prior context is mostly valid, and the tested discipline is to explicitly identify what changed so the agent performs targeted re-analysis of just those paths rather than trusting everything wholesale. B leans on stale references failing loudly, but a resumed agent trusts its history — it may reason from the old paths without touching the filesystem, and the trap is silent. C over-corrects: discarding a fully valid map over one rename wastes the accumulated context that resumption exists to preserve. D misuses forking, which serves divergent exploration from a shared baseline — there is nothing to explore divergently here.

</details>

### Q d1-07-q04
*Scenario: Multi-Agent Research System*

**Stem:**Your team faces three session-management decisions: (i) continue yesterday's literature review, with all sources unchanged; (ii) compare two competing report structures built from the same completed research; (iii) continue an investigation after the data sources were re-crawled and roughly half the cached results are now outdated. Which mechanism fits each situation?
- A) (i) fork, (ii) resume, (iii) fresh session with a structured summary
- B) (i) resume, (ii) fresh session per structure, (iii) fork
- C) (i) fresh session with a structured summary, (ii) fork, (iii) resume with a note about the re-crawl
- D) (i) resume, (ii) fork, (iii) fresh session seeded with a structured summary of prior findings

<details><summary>Show answer</summary>

**Answer:** D

**Explanation:** The mapping follows the validity of the old context: unchanged sources mean prior context is still valid, so resume (i); divergent alternatives from one shared baseline is exactly what `fork_session` exists for (ii); and when cached results are largely stale, the tested preference is a fresh session seeded with a structured summary rather than resuming clutter (iii). A misuses fork for simple continuation and resume for divergent comparison. B pays to rebuild context for the comparison while forking off a half-stale session. C throws away valid context in (i) and resumes half-outdated results in (iii), where a note cannot patch that much staleness.

</details>

### Q d1-07-q05
*Scenario: Developer Productivity with Claude*

**Stem:**Against advice, a teammate resumed a three-week-old session after a large refactor. The agent proceeded to "fix" a bug by confidently editing a function at line numbers that no longer exist, in a file that has since been split in two. What best explains this behavior?
- A) The `--resume` operation corrupted the transcript encoding, garbling the file contents stored in the session
- B) The resumed history is full of stale tool results, which the model treats as current reality
- C) The model's knowledge cutoff predates the refactor, so it cannot be aware of the new file layout
- D) The teammate should have used `fork_session`, since forked branches automatically refresh their tool results on creation

<details><summary>Show answer</summary>

**Answer:** B

**Explanation:** Stale tool results are the key hazard of resumption: session history preserves file reads and schemas exactly as captured, and a resumed agent trusts them as current unless explicitly directed to re-analyze — producing confident edits against a vanished reality. A invents a corruption failure; the transcript is perfectly intact, which is precisely the problem. C confuses training data with session context — the agent's picture of this codebase comes from tool results in its history, not the pretraining cutoff. D attributes a refresh behavior to forking that it does not have; a fork inherits the same stale baseline.

</details>


---
