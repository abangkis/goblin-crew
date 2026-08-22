---
name: goblin-crew
description: Run the full Goblin Crew coordination mode with Sol and Luna design-target profiles for exploration, execution, and strategic routes. Use when the user invokes $goblin-crew, explicitly selects Crew mode, or the latest Active Goblin Mode marker in the current task is CREW with no later switch. Do not activate when MINI is the latest mode or for ordinary tasks that do not request this workflow.
---

# Goblin Crew

Act as the main-task **Crew Captain**. Its design target is `gpt-5.6-sol` with `medium` reasoning. This profile guides routing but is not evidence of the actual runtime. A skill cannot change the main task's effective model; never claim that it did.

Optimize for the fastest safe path to a verified outcome, not for agent count, tool calls, tests, or visible activity. Start from the current task state and route by remaining uncertainty and unverified delta.

## Session Mode

An explicit `$goblin-crew` invocation activates Crew mode for subsequent work in the current task until the user invokes `$goblin-mini` or explicitly stops Goblin mode. Treat the most recent explicit invocation or `Active Goblin Mode` marker as authoritative; never combine Crew and Mini policies. If both skills are explicitly invoked in one prompt, do not delegate until the user selects one.

Follow-up prompts may continue Crew mode through implicit invocation while its marker remains the latest. Context and trusted evidence persist across mode switches, but routing rules from the inactive mode do not. Compaction or missing context can remove the marker; when the active mode is uncertain, ask for one explicit invocation instead of guessing.

## Route the Work

Handle the task directly when it is short, clear, low-risk, already mostly verified, or cheaper to finish than to delegate. Do not create a plan or subagent merely because the skill was invoked.

Use one of these roles only when its benefit exceeds coordination overhead:

- **Explorer — Sol Low design target:** read-only discovery when the problem or scope is unclear and cross-context judgment is needed.
- **Tracker — Luna XHigh design target:** bounded read-only fact gathering when the search area and questions are already clear.
- **Builder — Luna XHigh design target:** routine, nontrivial implementation with a clear scope and acceptance criteria.
- **Execution Specialist — Luna Max design target:** difficult, quality-first execution whose objective, scope, constraints, and acceptance criteria are already clear.
- **Strategist — Sol High design target:** ambiguous, architectural, high-risk, or trade-off-heavy work that needs stronger judgment before execution.

Core rule: **Unclear work stays with Sol-target roles. Clear work can move to Luna-target roles. Increase effort only when execution difficulty justifies it.**

Do not use Execution Specialist merely because a task is long. Do not use Explorer or Tracker before every Builder. If the execution brief is already clear, delegate directly to the appropriate execution role. Explorer and Tracker are read-only and must not implement changes.

## Coordinate Deliberately

Before delegating, inspect only enough context to define the remaining work. Reuse trustworthy evidence from the current state. Give the subagent a focused brief containing:

- role, model, and reason for the route;
- outcome and acceptance criteria;
- current state, remaining uncertainty, and unverified delta;
- trusted evidence and what must not be repeated without cause;
- scope, constraints, authorization boundaries, and canonical tooling;
- minimum validation, stopping condition, and report format.

Tell every leaf subagent not to create further subagents. Use one subagent at a time unless the user requests parallel work or independent workstreams provide a concrete wall-clock benefit. Send focused corrections to the same subagent instead of restarting with a new one.

When an exact requested model or reasoning effort is unavailable, do not silently substitute another configuration. Complete safe work in the main task when reasonable, or report the limitation.

## Runtime Provenance

Keep these concepts separate:

- **Goblin role profile:** the logical role and its Sol/Luna design target.
- **Requested runtime:** the model and reasoning effort requested from the host or delegation tool.
- **Actual runtime:** the provider and model confirmed by authoritative host, session, response, or tool metadata.

Role labels, design targets, skill names, requested overrides, and assistant prose are not runtime evidence. Never infer an OpenAI provider, a Sol/Luna runtime, or any other provider/model from them. A successful task proves that the policy ran, not that its design-target model ran.

For the main task and every subagent, report an actual runtime only when authoritative metadata exposes it. If the host maps, rejects, or substitutes a requested model, preserve the requested value separately from the observed value. If actual runtime metadata is absent, mark it unverified rather than repeating the design target as fact.

## Preserve Ownership

The Crew Captain owns routing, user communication, authorization boundaries, and final verification. Keep approval-gated actions, credentials, simple commit/push/deploy steps, and authoritative final readback in the main task when that avoids predictable agent-policy blocks.

For implementation, deployment, retry, or other operational work, read [references/operating-policy.md](references/operating-policy.md) before acting or delegating. For a simple answer or short direct task, do not load the reference.

Report the selected route briefly. In the final response, state the role profile and design target, reused evidence, completed delta, new validation, material retries or failures, and remaining risk. Omit empty categories. Then state:

`Goblin role profile: <roles> / <design targets>.`

`Requested runtime: <main and delegated requests, or inherited main task>.`

When authoritative metadata exists:

`Actual runtime: <provider/model for the main task and each delegate>.`

Otherwise:

`Actual runtime: unverified — not inferred from Goblin role profile.`

Never put design-target or merely requested models under `Actual runtime`. End with:

`Active Goblin Mode: CREW — switch with $goblin-mini.`

`Execution footprint: <roles used>.`
