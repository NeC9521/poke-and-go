# Poke & Go

**Don't babysit your agents. Let them kick their manager awake.**

工头喊一嗓子

**Version:** 1.1

You delegate three jobs. One agent finishes in two minutes, another takes an hour, and your manager has gone idle. Why should you have to keep asking whether the work is done?

Poke & Go gives your AI manager a reusable workflow: workers signal when they're done, the manager wakes up where supported, checks the actual delivery, and gets the next authorized job moving. Independent tasks stay independent, even when several finish at once.

## What it does

- **Wake on delivery.** Use native completion and actionable attention events where supported, with confirmed coverage for every newly delegated turn.
- **Keep parallel work parallel.** Track each task separately and keep its prompts and results out of other tasks.
- **Verify before moving on.** Check the actual output rather than trusting a "done" notification; retry or escalate only the affected task.
- **Keep you out of the loop until it matters.** Report accepted results, meaningful blockers, and decisions that need your input.
- **Aim for under a minute.** Measure time from actual worker completion to the start of manager verification. Use a shared 15-minute fallback check where supported to recover missed events.

## Get started

1. Import the `poke-and-go/` skill folder or its ZIP into an environment that supports [Agent Skills](https://agentskills.io/specification).
2. Delegate work as usual. Poke & Go detects the host's native completion and wake-up capabilities on first use and selects the simplest supported route.

Every new turn is registered and its event coverage confirmed before the manager moves on. If a native relay is waiting when new work arrives, update or promptly rearm it. A fallback timer catches missed events; it does not count as real-time wake.

No separate local setup command, server, API key, or third-party dependency to install. Your assistant handles capability discovery and validation. If the host requires permission for background execution, it will ask.

You can also invoke it explicitly:

> Use Poke & Go to manage my delegated tasks. Verify the available completion and wake-up route, keep independent tasks moving in parallel, and notify me only when a useful result is ready or my input matters.

## One skill, multiple runtimes

Poke & Go uses the open Agent Skills format. It adapts to the host, not the model's brand.

| Environment | Skill format | Delivery status |
| --- | --- | --- |
| ChatGPT / Codex | Compatible skill-enabled hosts | Idle and active event mechanism tested in one management environment; each installation must be verified |
| Claude Code | Native skills | Native background subagent completion documented; idle wake requires verification |
| Gemini CLI | Native skills | Native subagents documented; independently sleeping manager wake requires verification |
| GitHub Copilot | Agent Skills on supported surfaces | Core workflow portable; runtime delivery path requires verification |
| Other Agent Skills hosts | Depends on host | Core workflow; automatically choose the best available route |

See [runtime profiles](poke-and-go/references/platforms.md) for official documentation and capability boundaries. For Claude and Gemini consumer chat, skill availability and automated delegation vary with the actual product.

Poke & Go cannot add a runtime feature that the host does not expose. If it cannot wake an idle manager, it uses an available active-session or authorized scheduled fallback, or foreground follow-up. The 60-second target measures **start of verification**, not full acceptance or redispatch, and is never assumed from installation alone.

## What's included

- `poke-and-go/SKILL.md`: the manager's operating workflow.
- `poke-and-go/agents/openai.yaml`: optional OpenAI UI metadata.
- `poke-and-go/references/bootstrap.md`: automatic capability selection and safe fallback.
- `poke-and-go/references/platforms.md`: lightweight host-specific guidance.
- `poke-and-go/references/acceptance.md`: practical completion, isolation and wake-up tests.

## Poke & Go v1.1 — Never miss a poke.

- **Track every handoff.** Verify that each newly delegated task is covered by the event listener.
- **Keep up with changing queues.** Update or rearm the relay as new tasks join or existing ones finish, without blocking independent work.
- **Wake for blockers, too.** Where supported, route actionable requests to the manager, so routine decisions don't unnecessarily interrupt the user.
- **Keep it lightweight.** Reduce unrelated context in task handoffs and retain scheduled checks only as a fallback.

No new dependencies or manual setup. Native wake-up capabilities remain host-dependent.

No private project data, credentials, or account-specific configuration is included.
