# Runtime compatibility

Poke & Go follows the open [Agent Skills specification](https://agentskills.io/specification). This reference is a capability map, not a cross-vendor runtime library. Platform features change; inspect current tools and documentation before choosing a path. Do not silently install connectors, hook scripts, CLI programs, packages, credentials, or new services. If an integration is not already present, use the best available native route.

## Select a route based on observable support

| Route | Minimum required capability | What to promise |
| --- | --- | --- |
| Verified event wake | Authoritative worker terminal events and a durable manager invocation/resume path, tested while manager is idle | Measured idle delivery, with a 60-second verification-start target |
| Active event delivery | Native worker completion event or return, received by a live manager | Prompt follow-through while the manager is active; no idle guarantee |
| Scheduled reconciliation | An authorized durable scheduler and exact worker-status lookup | One bounded low-frequency reconciliation, not real-time delivery |
| Foreground/manual follow-up | Skill activation plus ordinary delegated work or task lookup | Isolation and verification only; no automatic wake |

Use the same private per-task registry and acceptance criteria in every route. Never treat a desktop alert to the human, hook exit, or status message alone as a successful manager invocation.

## OpenAI ChatGPT / Codex

- **Install:** Use the host's skill installation support or its documented skills directory. The optional `agents/openai.yaml` is OpenAI UI metadata; other hosts can ignore it.
- **Delivery:** In a compatible ChatGPT/Codex management environment, prefer native task/turn terminal events and native durable manager wake notifications. If the host exposes only a native multi-turn wait plus a durable child-to-parent completion event, the relay pattern in bootstrap is a candidate. Only use documented/discovered tools; do not assume the same interfaces are available on every ChatGPT surface.
- **Evidence:** The underlying event-and-relay mechanism was tested in one ChatGPT/Codex environment for idle and active receipt, concurrent completion, and isolated redispatch. The portable Poke & Go package was structurally validated; each installation still needs environment verification.
- **Source:** [Codex App Server](https://developers.openai.com/codex/app-server) documents the client/turn lifecycle and completion events. App-server events alone do not wake an idle cloud manager. Host-specific attention/approval events and dynamic wait membership must be verified separately; the manager cannot override permissions reserved for the user.

## Claude Code / Claude

- **Install:** Use the native Agent Skills installation supported by the host. Claude's web app also documents custom skill ZIP uploads.
- **Delivery:** Claude Code documents background subagents and completion notices returned to the launching conversation. Use that native result/notification, verify the worker's result, and follow through on independent tasks. Task-completion or subagent-stop hooks are additional signals only if already available; never use them as sole proof of successful completion or create global hooks automatically.
- **Boundary:** A live-session completion notification does not prove that an independently sleeping, suspended, or closed manager is automatically resumed. Test that lifecycle in the receiving environment. Claude web skill support does not imply Claude Code subagent capabilities.
- **Sources:** [Claude Code subagents](https://code.claude.com/docs/en/sub-agents), [Claude Code hooks](https://code.claude.com/docs/en/hooks), [Claude custom skills](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

## Gemini CLI / Gemini

- **Install:** The CLI implements Agent Skills and documents interoperable skill paths. Use the native skill loader.
- **Delivery:** Prefer the native return or documented completion signal from specialized subagents. Gemini CLI also documents background-shell completion and a notification hook; shell completion or an alert to a user is not, by itself, a worker-to-idle-manager wake route. Only use background or notification features that exist in the actual installation.
- **Boundary:** Use active delivery or an authorized scheduler if genuine manager wake is not demonstrated. Do not assume Gemini's consumer chat provides CLI skills or subagent facilities.
- **Sources:** [Gemini CLI skills](https://geminicli.com/docs/cli/skills/), [subagents](https://geminicli.com/docs/core/subagents/), [hooks](https://geminicli.com/docs/hooks/), [configuration](https://geminicli.com/docs/reference/configuration/).

## GitHub Copilot and other Agent Skills hosts

- **Install:** Use the host's native Agent Skills support (Copilot documents supported surfaces and conventional skill directories).
- **Delivery:** Discover worker task identifiers, authoritative completion state, current manager event/resume capabilities, and any authorized scheduler. Choose the strongest verified route from the table. Do not confuse a completed pull request or a human-facing status badge with a manager invocation.
- **Boundary:** A package can carry a reusable management procedure to any compatible host; it cannot add asynchronous runtime capability that is missing. No real-time promise without local evidence.
- **Source:** [GitHub Copilot Agent Skills](https://docs.github.com/en/copilot/concepts/customizations/agent-skills).

## Future interoperable event routes (not included)

If the environment already has a trusted Agent2Agent (A2A) integration, it may expose task status and optional asynchronous updates. Discover supported capability and validate authoritative task state after receipt. No A2A server, webhook, SDK or cross-account transport is installed by Poke & Go. [A2A streaming and asynchronous operations](https://a2a-protocol.org/latest/topics/streaming-and-async/).
