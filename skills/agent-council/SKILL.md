---
name: agent-council
description: Run independent Jaz threads with strong, distinct models selected from the live catalog and synthesize their findings. Use for requested councils or multiple model perspectives, open-ended architecture and product decisions, and high-stakes questions where fresh analysis can catch blind spots. Skip for narrow edits and simple lookups.
---

# Agent Council

A council gives the same problem to strong models working independently. Each seat is a full agent run, so convene one when more perspectives can change the outcome.

## Roster

1. Call `list_agent_options({})` before choosing seats. Apply the user's standing overrides for models, providers, reasoning, access and cost. Exclude choices that cannot satisfy a required override or a known account or quota limit. If the shortlist leaves gaps, use any catalog-advertised model search that fits those constraints.
2. Pick the three strongest eligible base models for the task. Judge strength by documented capabilities, flagship tier and task fit. Prefer three distinct providers or model families when similarly strong options exist, and favor perspectives outside your own model family when choices are otherwise comparable. Identify the underlying model across agents and routing providers. Count aliases and variants that share the same base model as one. Fill remaining seats with the strongest distinct base models available.
3. For each seat, use the user's prescribed effort where it applies. Otherwise choose the highest supported setting from that model's `reasoning.efforts`. If the model has no selectable effort, use its automatic reasoning or default. If a seat cannot run, replace it with the next eligible distinct model. If fewer than three qualify, report the coverage gap and proceed with the available perspectives and your own analysis.

## Tool calls

- For each authorized seat, call `create_thread` with the catalog's agent name and exact model ID, a task-specific slug and a self-contained prompt. Pass the model's `model_provider` as `modelProvider` when supplied and the chosen selectable effort as `thinking`. Include the goal, inputs, file paths and expected result in each prompt.
- Use the returned `threadId` with `wait_threads` and `read_thread`. `wait_threads` waits up to 50 seconds and can return when one seat finishes or needs input. Wait again for any seats still running.
- Use `send_message_to_thread` for follow-ups and `stop_thread` for a seat that is stuck or no longer needed.
- Seats that edit code need `"worktree": true` and disjoint scopes.

## Run

1. Reuse relevant council threads that match the selected models and effort. Start the other seats independently.
2. Give each seat the same task. Do your own analysis while they work.
3. Build a synthesis map, not a transcript: key claims, supporting evidence, contradictions, assumptions, gaps, and which seat exposed each item.
4. Fill gaps. When evidence is missing, reasoning is weak or seats disagree, send targeted follow-ups that ask the best-placed seat to verify, calculate, inspect code or defend a specific claim.
5. Synthesise one combined answer. Do not majority-vote or force convergence; combine coverage and keep useful minority views.

Tell seats to:

- Answer the original task completely.
- Use source and code evidence where relevant.
- Create intermediate files, scripts, calculations or probes when they help answer the question.
- State assumptions, confidence, risks, and what would change the conclusion.
- In a critique pass, adopt strong peer points, reject weak ones with reasons, and keep plausible minority views.

Iterate actively: send corrections, ask follow-up questions, challenge weak claims, and push seats that miss evidence or get something wrong. The goal is the strongest final answer, not a polite transcript of first drafts.

## Synthesis discipline

- Treat seats as reasoning probes, not panelists to quote.
- Merge overlapping points, drop duplicates, and make the final answer read as one coherent view.
- Use each seat's unique contribution to repair blind spots: missing sources, alternative mechanisms, code paths, risks, counterexamples, implementation details or tests.
- When seats disagree on facts, share the exact evidence and investigate; the dissenting seat may be right and you may be wrong.
- Use later turns to improve coverage and correctness, not to steer seats toward the answer you expected.
- If a disagreement stays unresolved, state the live crux and why it matters.
- Give individual reports only when the user asks for them or the disagreement itself is the deliverable.

## Guardrails

- Never let two seats edit the same files.
- Mention failed or unavailable seats only when coverage suffers.
- Lead the final answer with the integrated synthesis and an actionable conclusion. Add a short council note only when useful: roster, live disagreements, confidence, next check.
