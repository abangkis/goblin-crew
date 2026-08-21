# Goblin Crew Operating Policy

Read this reference for implementation, debugging, build, release, deployment, retry, or other operational tasks. Apply only the sections relevant to the current request.

## State and Evidence

Determine the unfinished outcome before choosing a route. Inventory relevant evidence already produced in the current workflow: reviewed diffs, tests, lint, builds, artifacts, commits, pushes, deployments, manifests, and health checks.

Prior successful evidence remains valid while its relevant source, configuration, dependencies, toolchain, environment, and tested artifact are unchanged. A commit, push, readback, or metadata-only change does not by itself invalidate a passing test or build.

Repeat evidence only when:

- an input covered by that evidence changed;
- a rollback changed the tested payload or state;
- the earlier command did not cover a current acceptance criterion; or
- concrete evidence makes the old result unreliable.

## Execution Brief

Use this compact contract when delegating:

```text
Role and model:
Outcome:
Acceptance criteria:
Current state:
Remaining uncertainty or delta:
Trusted evidence and scope:
Do not repeat without cause:
Files or components in scope:
Constraints and authorization:
Canonical tooling:
Minimum validation:
Stopping condition:
Report: changes, commands, results, evidence, and residual risk.

Work only on the stated scope and delta. Trust listed successful evidence while
its relevant inputs remain unchanged. Do not repeat passing investigation,
tests, lint, builds, or deployments without a concrete reason. Use canonical
tooling. Do not create subagents. Stop and return to the Crew Captain when a
material decision falls outside the brief.
```

## Validation Budget

- Run the narrowest test that proves the changed delta first.
- Expand validation only when a relevant boundary changed, a narrow test failed, or an acceptance criterion requires it.
- One unchanged input state needs one trustworthy validation sequence.
- Do not rerun contracts, boundaries, compositions, lint, or full builds merely for reassurance.
- Commit and push do not change the payload and do not require a rebuild.
- Deployment must not automatically rerun a build or full validation suite when deploying the same verified artifact.
- Verify the subagent's evidence and actual result; do not duplicate its whole workflow.

## Canonical Tooling

Before builds, releases, deployments, or platform-specific operations:

1. Find the repository's canonical entry point in its instructions, scripts, `AGENTS.md`, runbooks, and previously successful commands.
2. Use the specified shell, runtime, script, working directory, and parameters.
3. Prefer the command already proven in the same workflow.
4. Do not switch shells or entry points speculatively.
5. Use an alternative only with a concrete compatibility reason.

On Windows, do not assume `pwsh` and Windows PowerShell 5.1 are interchangeable.

## Retry and Rollback Budget

Never blind-retry. After a failure:

1. Read the error and isolate the failed stage.
2. Classify the cause as code, tooling, environment, policy, or external state.
3. Change only a condition causally related to the failure.
4. Retry only the failed stage, not the entire pipeline.
5. Allow at most one retry of the same stage after a material change or clear diagnosis.
6. If that retry fails, stop and report the blocker or request a decision.

After an automatic rollback, inspect the resulting state. Do not rebuild or revalidate if it restored the same verified payload. If it changed state, validate only the affected portion.

## Push, Deploy, Poll, and Readback

- Keep approval-gated or policy-sensitive actions with the Crew Captain when possible.
- Commit and push once after the validation gate passes.
- Use canonical deployment tooling on the first attempt.
- Poll only genuinely asynchronous operations without an authoritative completion signal.
- Bound polling intervals and timeouts; stop as soon as success or failure is authoritative.
- Perform one consolidated final readback covering only relevant evidence such as the remote commit, artifact or manifest identity, deployment status, and health.
- Do not repeat readback through multiple mechanisms when one authoritative source is sufficient.

## Authorization

- For answer, explanation, review, diagnosis, or planning requests: inspect and report; do not implement unless requested.
- For requested change, build, fix, publish, push, or deployment work: perform in-scope actions and relevant non-destructive validation without extra confirmation unless active policy requires it.
- Require confirmation for destructive actions, unrequested external writes, purchases, sensitive-data use, or material scope expansion.
