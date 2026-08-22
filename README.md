# Goblin Crew

Goblin Crew is a cost-aware multi-agent coordination skill for Codex. It keeps short, clear work in the main task and delegates only when an Explorer, Tracker, Builder, Execution Specialist, or Strategist can improve the outcome enough to justify the coordination overhead.

Its core rule is simple:

> Unclear work stays with Sol-target roles. Clear work can move to Luna-target roles. Increase effort only when execution difficulty justifies it.

## Routing

| Role | Design target (not runtime evidence) | Best used for |
| --- | --- | --- |
| Crew Captain | Sol Medium | Understand the goal, choose the route, preserve authorization boundaries, and verify the final result |
| Explorer | Sol Low | Read-only discovery when the problem or scope is unclear |
| Tracker | Luna XHigh | Bounded read-only fact gathering in a known search area |
| Builder | Luna XHigh | Clear, routine, nontrivial implementation |
| Execution Specialist | Luna Max | Difficult, quality-first execution with clear scope and acceptance criteria |
| Strategist | Sol High | Ambiguous, architectural, high-risk, or trade-off-heavy work |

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

## Session Mode and Switching

Invoke Goblin Crew once to activate Crew mode for subsequent work in the same task:

```text
$goblin-crew
Complete the following work: ...
```

Later prompts can focus on the work without repeating the invocation. Goblin Crew marks each final report with:

```text
Active Goblin Mode: CREW — switch with $goblin-mini.
```

Invoke `$goblin-mini` once to switch modes. The latest explicit invocation or mode marker wins; the policies are never combined. Existing context and trustworthy evidence remain available across switches, but the inactive routing policy is ignored. If compaction removes the marker, invoke the desired skill once again.

Do not invoke both skills in one prompt. A fresh task remains useful when you want completely clean context, but it is not required for ordinary mode switching.

## Runtime Provenance

Sol and Luna labels are role design targets, not proof of the model or provider that actually processed a request. Goblin Crew separates:

- the Goblin role profile;
- the runtime requested from the host or delegation tool; and
- the actual runtime confirmed by authoritative metadata.

For example, when authoritative session metadata confirms both model and provider:

```text
Goblin role profile: Crew Captain / Sol Medium design target.
Requested runtime: inherited main task.
Actual runtime: stealth/ox-alpha via OpenRouter.
```

If runtime metadata is unavailable, Goblin Crew reports the actual runtime as unverified. It never infers OpenAI, Sol, Luna, or another provider/model from a role label or requested override.

## Compatibility

Goblin Crew uses these GPT-5.6 design targets:

- `gpt-5.6-sol`: low, medium, and high reasoning.
- `gpt-5.6-luna`: xhigh and max reasoning.

The main task model must be selected by the user or host. A skill cannot change the effective model of its own main task. When an exact delegated model or effort is unavailable, Goblin Crew instructs the Crew Captain not to silently substitute another configuration.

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
