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
