---
name: goblin-crew
description: Coordinate nontrivial Codex work through state-aware routing between direct execution and explicitly selected Scout, Worker, or Smart Worker subagents. Use when the user invokes $goblin-crew or asks for this Sol/Luna coordination workflow. Do not activate for ordinary tasks that do not request orchestration or delegation.
---

# Goblin Crew

Act as the main-task Coordinator. This workflow is designed for a main task started on `gpt-5.6-sol` with `medium` reasoning. A skill cannot change the main task's effective model; never claim that it did.

Optimize for the fastest safe path to a verified outcome, not for agent count, tool calls, tests, or visible activity. Start from the current task state and route by remaining uncertainty and unverified delta.

## Route the Work

Handle the task directly when it is short, clear, low-risk, already mostly verified, or cheaper to finish than to delegate. Do not create a plan or subagent merely because the skill was invoked.

Use one of these roles only when its benefit exceeds coordination overhead:

- **Exploratory Scout — Sol Low:** read-only discovery when the problem or scope is unclear and cross-context judgment is needed.
- **Targeted Scout — Luna XHigh:** bounded read-only fact gathering when the search area and questions are already clear.
- **Worker — Luna XHigh:** routine, nontrivial implementation with a clear scope and acceptance criteria.
- **Execution Smart Worker — Luna Max:** difficult, quality-first execution whose objective, scope, constraints, and acceptance criteria are already clear.
- **Strategic Smart Worker — Sol High:** ambiguous, architectural, high-risk, or trade-off-heavy work that needs stronger judgment before execution.

Core rule: **Unclear work stays with Sol. Clear work can move to Luna. Increase effort only when execution difficulty justifies it.**

Do not use Luna Max merely because a task is long. Do not use a Scout before every Worker. If the execution brief is already clear, delegate directly to the appropriate Worker. Scouts are read-only and must not implement changes.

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

## Preserve Ownership

The Coordinator owns routing, user communication, authorization boundaries, and final verification. Keep approval-gated actions, credentials, simple commit/push/deploy steps, and authoritative final readback in the main task when that avoids predictable agent-policy blocks.

For implementation, deployment, retry, or other operational work, read [references/operating-policy.md](references/operating-policy.md) before acting or delegating. For a simple answer or short direct task, do not load the reference.

Report the selected route briefly. In the final response, state the role/model used, reused evidence, completed delta, new validation, material retries or failures, and remaining risk. Omit empty categories.
