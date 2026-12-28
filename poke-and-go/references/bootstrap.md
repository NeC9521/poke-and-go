# Automatic native capability selection

Run automatically at the first actual multi-agent assignment (or explicit enablement request), and repeat only when the host or route changes or verification fails. Do not make the owner perform a separate setup workflow. Use only capabilities already present in the hosting application. Do not install dependencies or services, create API keys, modify system files, or require local environment configuration. Installation alone does not grant additional tool access, background monitoring permissions, or wake privileges.

## Choose the smallest working route

1. Discover current platform tools for starting/reading worker turns, waiting for terminal events, waking a durable manager, saving private operational state, and scheduling a bounded fallback. Check availability via current tool descriptions or official documentation. Do not rely on a tool name from a different account. Use the owner's actual platform, not copied account IDs or hard-coded endpoints.
2. Prefer a native completion event directly to a durable manager. If there is a native multi-turn completion wait but no direct manager callback, use a durable child relay *only* if its own completion is delivered to and wakes the manager. The relay receives only opaque task and turn identifiers, not the prompts, full outputs, or secrets. Wait for the first terminal event, collect other ready events in a short bounded window (about 10 seconds at most), return the minimal IDs and timestamps, then finish the relay turn so its native completion wakes the manager. On wake, the manager verifies each actual worker rather than treating the relay receipt as truth.
3. In an active manager, the same native wait may be used directly. Use one registry for both paths and deduplicate identically. If the platform supports only active-session events, report that limitation. Use a shared low-frequency authorized scheduled check only if available, and label that as degraded mode rather than idle real-time wake-up.
4. Reuse platform-private durable state or an authorized private local registry. Store exact IDs and the task's own reference/approval scope; do not copy confidential content into notification metadata. If state or event delivery is not durable across restarts, disclose it. A missing event route or stale cursor should be detected at the next reconciliation, not silently dropped. Retain actual pending IDs until verified; recover from transient errors with bounded retries.
5. Set one fallback check with a 15-minute target interval when supported. Enable it only while pending work is active; pause when none remain. It must read the same current registry, never maintain a conflicting duplicate queue. No per-project timer by default.
6. Automatically verify the exact host/account route. Establish minimal wake coverage with a synthetic test only when authorized; otherwise observe the first real authorized worker without impeding execution. For a production real-time claim, complete the applicable acceptance suite. Report a concise status only if a meaningful capability is missing or a permission is necessary. Reuse the verified route for later work.

## Minimal registry shape (illustrative, not a required database)

Each entry needs:
- task_id, host_id, conversation_id, turn_id (unique combined worker identity);
- task-local objective, stage, deliverable reference, acceptance conditions, authorization reference, dependencies;
- terminal status, terminal timestamp if known, first verification timestamp, verification/dispatch state, processed event identity.

Event data needs only turn identity, terminal hint and timestamp/cursor where supplied. Unknown event IDs must not start work. Keep only relevant private task state and access it through the approved account. Prefer transactional or serialized registry updates when events overlap; lock only registry mutations, not independent worker execution. Re-read after claiming a turn, persist the verification/dispatch receipt, and make retries idempotent. If a dispatch response is ambiguous, confirm worker state before retrying.

## Platform notes

Read [platforms.md](platforms.md) for documented capabilities and candidate routes on the actual host. The core workflow is model- and host-independent. Prefer a verified native event and resume route; do not infer it from the existence of a notification or a Stop hook. No external service, dependency or notification channel is installed.
