# Goblin Crew

Goblin Crew is a cost-aware multi-agent coordination skill for Codex. It keeps short, clear work in the main task and delegates only when a focused Scout, Worker, or Smart Worker can improve the outcome enough to justify the coordination overhead.

Its core rule is simple:

> Unclear work stays with Sol. Clear work can move to Luna. Increase effort only when execution difficulty justifies it.

## Routing

| Role | Model and effort | Best used for |
| --- | --- | --- |
| Coordinator | Sol Medium | Understand the goal, choose the route, preserve authorization boundaries, and verify the final result |
| Exploratory Scout | Sol Low | Read-only discovery when the problem or scope is unclear |
| Targeted Scout | Luna XHigh | Bounded read-only fact gathering in a known search area |
| Worker | Luna XHigh | Clear, routine, nontrivial implementation |
| Execution Smart Worker | Luna Max | Difficult, quality-first execution with clear scope and acceptance criteria |
| Strategic Smart Worker | Sol High | Ambiguous, architectural, high-risk, or trade-off-heavy work |

Goblin Crew does not delegate merely because it was invoked. Short, clear, low-risk, or already-verified work stays in the main task.

## Install

Ask Codex to install the skill from this repository:

```text
Use $skill-installer to install goblin-crew from
https://github.com/abangkis/goblin-crew
```

Alternatively, copy this repository into your personal Codex skills directory:

```text
~/.codex/skills/goblin-crew/
```

Start a new Codex task after installation so the skill catalog is refreshed.

## Use

Start the main task with GPT-5.6 Sol at medium reasoning, then invoke the skill explicitly:

```text
$goblin-crew

Implement the following change:
[describe the task, constraints, and desired outcome]
```

You may write the task in any language. The skill instructions are in English, but Goblin Crew does not force the language of the final response.

## What It Optimizes

- Fast direct execution for small tasks.
- Delegation based on remaining uncertainty and unverified delta.
- Reuse of trustworthy tests, builds, and other evidence.
- Narrow validation before broad suites.
- Repository-canonical tooling.
- One causally justified retry instead of blind retries.
- One authoritative final readback instead of repeated polling.
- Leaf subagents that do not recursively delegate.

## Switching Coordination Skills

The recommended practice is to start a new Codex task when switching between [Goblin Mini](https://github.com/abangkis/goblin-mini) and [Goblin Crew](https://github.com/abangkis/goblin-crew). A fresh task gives the new skill a clean coordination context and makes its routing decisions easier to understand.

Switching skills inside an existing task is still possible: explicitly invoke the desired skill in a later prompt. Be aware that:

- The main task model does not change automatically.
- Existing context, evidence, and earlier routing decisions remain in the task and may influence the new route.
- Invoking both skills in the same prompt can create ambiguous routing because their policies overlap but select different Scout and Smart Worker configurations.

Use only one coordination skill per prompt. Prefer Goblin Mini for the leanest cost-aware route, and start a fresh task with Goblin Crew when stronger Sol-based exploration or strategic judgment is needed.

## Compatibility

Goblin Crew is designed around these GPT-5.6 configurations:

- `gpt-5.6-sol`: low, medium, and high reasoning.
- `gpt-5.6-luna`: xhigh and max reasoning.

The main task model must be selected by the user or host. A skill cannot change the effective model of its own main task. When an exact delegated model or effort is unavailable, Goblin Crew instructs the Coordinator not to silently substitute another configuration.

## Structure

```text
goblin-crew/
|-- SKILL.md
|-- agents/
|   `-- openai.yaml
`-- references/
    `-- operating-policy.md
```

`SKILL.md` contains the routing policy. The operating reference is loaded only for implementation, debugging, build, release, deployment, retry, or other operational work.

## License

MIT
